# ImuTracker 说明文档

## 1. 概述

`cartographer::mapping::ImuTracker` 是 Cartographer 中一个轻量级的 IMU 姿态跟踪器。

它不估计速度、位置，也不做完整 IMU 预积分，而是根据 IMU 的角速度和线加速度观测，维护一个“重力对齐”的姿态四元数。

核心思想：

1. 用角速度积分预测姿态变化；
2. 用线加速度的低通平均估计重力方向；
3. 用重力方向修正姿态的 roll/pitch；
4. yaw 绕重力轴旋转，重力观测无法约束 yaw，因此 yaw 只能靠角速度积分，会漂移。

---

## 2. 坐标系与变量约定

理解代码前需要明确：

- `orientation_`：当前姿态四元数，表示从 **IMU 坐标系** 到 **世界/重力对齐坐标系** 的旋转。世界坐标系的 z 轴与重力方向对齐。
- `gravity_vector_`：在 **IMU 坐标系** 下表示的重力/加速度方向估计。它不是世界系重力，而是 IMU 系下的方向。
- `imu_angular_velocity_`：最近一次 IMU 角速度观测，在 IMU 坐标系下，单位通常是 rad/s。
- 理论上应满足：

```text
orientation_ * gravity_vector_ ≈ UnitZ
```

即 `orientation_ * gravity_vector_` 在世界系下近似指向 z 轴正方向。

代码中的检查：

```cpp
CHECK_GT((orientation_ * gravity_vector_).z(), 0.);
CHECK_GT((orientation_ * gravity_vector_).normalized().z(), 0.99);
```

用于验证修正后重力方向在世界系下朝上，并且已经近似对齐世界 z 轴。

---

## 3. 成员变量作用

| 成员变量 | 作用 |
|---|---|
| `imu_gravity_time_constant_` | 重力方向指数移动平均的时间常数，单位秒。越大，重力方向越平滑、响应越慢；越小，跟随越快但更容易受运动加速度污染。构造后不变。 |
| `time_` | 当前跟踪时刻。`Advance()` 后更新；`AddImuLinearAccelerationObservation()` 用当前 `time_` 计算与上一次线加速度观测的时间差。 |
| `last_linear_acceleration_time_` | 上一次线加速度观测的时间。用于计算指数移动平均的 `delta_t`。初始为 `common::Time::min()`，表示还没有收到过线加速度观测。 |
| `orientation_` | 当前姿态四元数，IMU 系到重力对齐世界系。初始为单位四元数，表示初始假设 IMU 与世界系对齐。 |
| `gravity_vector_` | IMU 系下的重力/加速度方向估计。初始为 `UnitZ()`，即假设初始重力沿 IMU 的 z 轴。通过线加速度观测做指数平滑。 |
| `imu_angular_velocity_` | 最近一次角速度观测，IMU 系。初始为零。`Advance()` 用它做零阶保持积分。 |

---

## 4. 构造函数

```cpp
ImuTracker::ImuTracker(const double imu_gravity_time_constant,
                       const common::Time time)
    : imu_gravity_time_constant_(imu_gravity_time_constant),
      time_(time),
      last_linear_acceleration_time_(common::Time::min()),
      orientation_(Eigen::Quaterniond::Identity()),
      gravity_vector_(Eigen::Vector3d::UnitZ()),
      imu_angular_velocity_(Eigen::Vector3d::Zero()) {}
```

### 实现过程

1. 保存重力时间常数；
2. 保存初始时间；
3. `last_linear_acceleration_time_` 设为极小值，作为“尚未收到线加速度”的哨兵；
4. 姿态初始化为单位四元数；
5. 重力方向初始化为 IMU 系 z 轴；
6. 角速度初始化为零。

### 原理说明

初始时刻假设 IMU 坐标系与重力对齐世界坐标系一致。初始 yaw 没有绝对观测，只是相对定义为 0。

---

## 5. `Advance(common::Time time)`

```cpp
void ImuTracker::Advance(const common::Time time) {
  CHECK_LE(time_, time);
  const double delta_t = common::ToSeconds(time - time_);
  const Eigen::Quaterniond rotation =
      transform::AngleAxisVectorToRotationQuaternion(
          Eigen::Vector3d(imu_angular_velocity_ * delta_t));
  orientation_ = (orientation_ * rotation).normalized();
  gravity_vector_ = rotation.conjugate() * gravity_vector_;
  time_ = time;
}
```

### 功能

把跟踪时间从 `time_` 推进到 `time`，并用当前保存的角速度积分更新姿态。

### 实现过程

1. `CHECK_LE(time_, time)` 保证时间单调不倒退。
2. 计算时间差：

```text
delta_t = ToSeconds(time - time_)
```

3. 计算旋转向量：

```text
theta = imu_angular_velocity_ * delta_t
```

其中 `imu_angular_velocity_` 是 IMU 系角速度。`AngleAxisVectorToRotationQuaternion` 把轴角向量转成四元数，表示旋转 `exp(omega * delta_t)`。

4. 更新姿态：

```cpp
orientation_ = (orientation_ * rotation).normalized();
```

这里右乘 `rotation`，因为角速度是在 IMU 局部坐标系下表达的增量旋转。归一化用于抑制四元数数值漂移。

5. 更新 `gravity_vector_`：

```cpp
gravity_vector_ = rotation.conjugate() * gravity_vector_;
```

`gravity_vector_` 是 IMU 系下的重力方向。IMU 自身旋转了 `rotation` 后，固定在世界的重力在 IMU 系下会反向旋转，因此使用 `rotation.conjugate()`，即逆旋转。

6. 更新 `time_`。

### 数学原理

若更新前有：

```text
q * g = g_world
```

更新后：

```text
q' = q * R
g' = R^{-1} * g
```

则：

```text
q' * g' = q * R * R^{-1} * g = q * g = g_world
```

所以世界系下的重力方向保持不变。

### 注意

`Advance()` 使用的是最近一次保存的角速度，并在整个 `delta_t` 内假设角速度恒定，即零阶保持积分。

---

## 6. `AddImuLinearAccelerationObservation(...)`

```cpp
void ImuTracker::AddImuLinearAccelerationObservation(
    const Eigen::Vector3d& imu_linear_acceleration) {
  const double delta_t =
      last_linear_acceleration_time_ > common::Time::min()
          ? common::ToSeconds(time_ - last_linear_acceleration_time_)
          : std::numeric_limits<double>::infinity();
  last_linear_acceleration_time_ = time_;
  const double alpha = 1. - std::exp(-delta_t / imu_gravity_time_constant_);
  gravity_vector_ =
      (1. - alpha) * gravity_vector_ + alpha * imu_linear_acceleration;
  const Eigen::Quaterniond rotation = FromTwoVectors(
      gravity_vector_, orientation_.conjugate() * Eigen::Vector3d::UnitZ());
  orientation_ = (orientation_ * rotation).normalized();
  CHECK_GT((orientation_ * gravity_vector_).z(), 0.);
  CHECK_GT((orientation_ * gravity_vector_).normalized().z(), 0.99);
}
```

### 功能

用线加速度观测更新 IMU 系下的重力方向估计，并修正姿态，使重力方向与世界 z 轴对齐。

### 实现过程

#### 6.1 计算时间差

```cpp
const double delta_t =
    last_linear_acceleration_time_ > common::Time::min()
        ? common::ToSeconds(time_ - last_linear_acceleration_time_)
        : std::numeric_limits<double>::infinity();
```

- 如果这是第一次收到线加速度观测，`last_linear_acceleration_time_` 还是 `min()`，则 `delta_t = infinity`。
- 否则计算当前 `time_` 与上一次线加速度观测时间之间的秒数。

注意：这里使用的是当前 `time_`，不是函数参数。因此调用这个函数前，通常应先用 `Advance()` 把 `time_` 推进到该线加速度观测的时间。

然后：

```cpp
last_linear_acceleration_time_ = time_;
```

记录本次线加速度观测时间。

#### 6.2 指数移动平均更新重力方向

```cpp
const double alpha = 1. - std::exp(-delta_t / imu_gravity_time_constant_);
gravity_vector_ =
    (1. - alpha) * gravity_vector_ + alpha * imu_linear_acceleration;
```

这是标准的一阶指数移动平均：

```text
alpha = 1 - exp(-delta_t / tau)
g_new = (1 - alpha) * g_old + alpha * a_obs
```

其中：

- `tau` 是 `imu_gravity_time_constant_`；
- `a_obs` 是 IMU 线加速度观测；
- 第一次观测时 `delta_t = infinity`，所以 `alpha = 1`，直接令 `gravity_vector_ = imu_linear_acceleration`；
- 之后 `delta_t` 越大，`alpha` 越大，越相信新观测；`delta_t` 越小，`alpha` 越小，越平滑。

原理：假设运动较慢时，平均线加速度方向近似重力方向，因此可以用低通滤波提取重力方向。时间常数越大，对运动加速度越鲁棒，但响应越慢。

#### 6.3 用重力方向修正姿态

```cpp
const Eigen::Quaterniond rotation = FromTwoVectors(
    gravity_vector_, orientation_.conjugate() * Eigen::Vector3d::UnitZ());
orientation_ = (orientation_ * rotation).normalized();
```

这里：

- `gravity_vector_` 是当前估计的 IMU 系重力方向；
- `orientation_.conjugate() * Eigen::Vector3d::UnitZ()` 是“世界系 z 轴在 IMU 系下的表示”。因为 `orientation_` 把 IMU 系转到世界系，其共轭把世界系转到 IMU 系；
- `FromTwoVectors(a, b)` 返回一个最小旋转四元数，把向量 `a` 的方向旋转到向量 `b` 的方向；
- 因此 `rotation` 是把当前重力方向 `gravity_vector_` 对齐到“世界 z 轴在 IMU 系中的方向”的旋转；
- 然后右乘到 `orientation_` 上：

```text
q_new = q_old * R
```

于是：

```text
q_new * g = q_old * R * g = q_old * (q_old^{-1} * UnitZ) = UnitZ
```

即修正后重力方向在世界系下对齐 z 轴。

这个修正只利用重力方向约束，因此主要修正 roll 和 pitch。绕重力轴的 yaw 旋转不会改变重力方向，所以 `FromTwoVectors` 通常不会修正 yaw。

#### 6.4 检查

```cpp
CHECK_GT((orientation_ * gravity_vector_).z(), 0.);
CHECK_GT((orientation_ * gravity_vector_).normalized().z(), 0.99);
```

- `orientation_ * gravity_vector_` 把 IMU 系重力方向转到世界系；
- 检查其 z 分量为正，防止重力方向翻转；
- 检查归一化后 z 分量大于 0.99，保证已经近似与世界 z 轴对齐。

这是调试/运行时断言，不是算法输出。若失败说明数据异常或姿态修正出现严重问题。

---

## 7. `AddImuAngularVelocityObservation(...)`

```cpp
void ImuTracker::AddImuAngularVelocityObservation(
    const Eigen::Vector3d& imu_angular_velocity) {
  imu_angular_velocity_ = imu_angular_velocity;
}
```

### 功能

保存最近一次 IMU 角速度观测，供后续 `Advance()` 积分使用。

### 实现过程

它不会立即更新 `orientation_`，只是覆盖 `imu_angular_velocity_`。

典型流程是：

1. 先 `Advance(t)` 到当前观测时间；
2. 再更新角速度观测；
3. 下一次 `Advance(t_next)` 时用新角速度积分。

---

## 8. `time()` 和 `orientation()`

```cpp
common::Time time() const { return time_; }
Eigen::Quaterniond orientation() const { return orientation_; }
```

简单 getter：

- `time()` 返回当前跟踪时刻；
- `orientation()` 返回当前姿态估计四元数。

---

## 9. 总体数据流和原理总结

这个类的工作流程可以概括为：

1. `Advance(t)`：用最近角速度把姿态从旧时间积分到新时间，同时把 IMU 系重力方向反向旋转，保持世界系重力不变；
2. `AddImuLinearAccelerationObservation(a)`：用指数移动平均更新 IMU 系重力方向，然后用 `FromTwoVectors` 修正姿态的 roll/pitch；
3. `AddImuAngularVelocityObservation(omega)`：保存角速度，供下一次 `Advance()` 使用。

### 为什么 roll/pitch 不漂移

- 重力方向提供两个绝对方向约束；
- 线加速度平均近似重力，因此可以不断修正 roll/pitch。

### 为什么 yaw 会漂移

- 绕重力轴旋转不改变重力方向；
- 线加速度观测无法观测 yaw；
- yaw 只能靠角速度积分，角速度零偏和噪声会累积。

---

## 10. 类定位

`ImuTracker` 的定位是：

> 用 IMU 维护一个重力对齐的姿态估计，为 Cartographer 的位姿外推和重力对齐提供支持，而不是完整的 IMU 状态估计器。

---

## 11. 使用注意事项

1. 调用 `Advance()` 时时间必须单调不倒退，否则 `CHECK_LE(time_, time)` 会失败。
2. `AddImuLinearAccelerationObservation()` 使用当前 `time_` 计算时间差，因此通常应先调用 `Advance()` 推进到该观测时间。
3. `AddImuAngularVelocityObservation()` 只保存角速度，不会立即改变姿态。
4. 线加速度观测应理解为“包含重力影响的比力/加速度观测”，慢速运动时其平均方向近似重力方向。
5. `imu_gravity_time_constant_` 需要根据 IMU 频率和运动特性调节：过大响应慢，过小容易受运动加速度干扰。
6. 该类无法修正 yaw 漂移，yaw 精度依赖角速度积分和后续其他传感器/扫描匹配约束。