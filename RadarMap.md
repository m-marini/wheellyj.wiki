# Formal Robotics Specification – RadarMap and Sensor Event Correlation

## 1. System Overview

The system models a robotic perception stack that integrates lidar-based spatial mapping with camera-based event recognition and proximity sensor event. The objective is to maintain a consistent representation of the environment and to correlate heterogeneous sensor events in time.

---

## 2. RadarMap Representation

The **RadarMap** is a discrete 2D occupancy structure defined as a grid of square cells.

Each cell stores the following state variables:

* `t_last_lidar`: timestamp of the last lidar event (obstacle-related)
* `ΔOcclusion`: difference between the number of obstacle element lidar signals and no obstacle element lidar signals
* `t_last_contact`: timestamp of the last detected proximity signal

Each cell represents a local estimate of environmental occupancy derived from lidar observations.

---

## 3. Lidar Event Processing Model

### 3.1 Input Definition

A lidar event is defined as:

```
L = (t, r, S)
```

where:

* `t` is the timestamp
* `r` is the sensor direction
* `S` is the set of measured returns

---

### 3.2 Geometric Projection

For each grid cell, the system computes:

* `P_near`: closest point to sensor within the receptive field
* `P_far`: farthest point within the receptive field

Each point is evaluated in terms of:

* Euclidean distance `d`
* direction vector `θ` relative to sensor frame

Let:

* `d_near` be the distance to `P_near`
* `d_max` be the maximum sensor range

---

### 3.3 Update Function

Each grid cell is updated according to the following deterministic rule set:

#### Case 1 – Valid Occlusion Detection

If:

* `P_near` exists
* `d_near ≤ d_max`
* a valid occlusion is observed

Then:

* increment `ΔOcclusion` count
* update `t_last_lidar ← t`

---

#### Case 2 – Non-occlusion Consistent Return

If:

* `P_near` exists
* `d_near ≤ d_max`
* no occlusion is detected
* the measurement lies beyond `P_near` along the same ray

Then:

* decrement `ΔOcclusion` count
* update `t_last_lidar ← t`

---

#### Case 3 – No Update Condition

In all other cases:

* the cell state remains unchanged

---

## 4. Camera Event Model

### 4.1 Definition

A camera event is defined as:

```
C = (t, m, d)
```

where:

* `t` is the timestamp
* `m` is the recognized marker
* `d` is the marker direction relative to the camera frame

---

### 4.2 Temporal Correlation Constraint

Each camera event must be associated with a proximity event such that:

Let:

* `t_p` be the proximity event timestamp
* `t_c` be the camera event timestamp
* `Δt_corr` be the correlation window

A valid association satisfies:

```
t_p < t_c ≤ t_p + Δt_corr
```

---

## 5. Robot State Classification

The system defines a discrete state space for camera-proximity correlation:

### 5.1 Missing Camera Event

Occurs if:

* no camera event exists, or
* the camera event occurs before the proximity event

---

### 5.2 Valid Camera Event

Occurs if:

* `t_c` follows `t_p`
* `t_c` lies within `Δt_corr`

---

### 5.3 Invalid Camera Event

Occurs if:

* `t_c` follows `t_p`
* `t_c` exceeds `Δt_corr`

In this case, spatial correspondence cannot be reliably established.

---

## 6. System Assumptions

* Sensor timestamps are globally ordered or synchronized
* Lidar and camera events are processed in discrete time steps
* Geometric projections assume a calibrated and fixed sensor frame relationship
* Grid resolution is uniform and static

---

## 7. Version

Release: **0.18.0**

---
