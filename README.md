# ORBITA

Spacecraft Guidance, Navigation & Control library written in HAL/S.

ORBITA provides the numerical primitives and flight-software building blocks
required to operate a small-to-medium uncrewed spacecraft in low Earth or
geostationary orbit. The library was extracted from heritage on-board
software for the GS-7 bus and has been generalised so that it can be
re-used on follow-on programmes.

## Capabilities

* Vector / matrix / quaternion algebra (3-D, single precision SCALAR
  matching HAL/S default).
* Two-line element (NORAD TLE) parsing and Brouwer mean-element to
  osculating-element conversion.
* J2-perturbed analytic orbital propagator (good to ~1 km/orbit for
  altitudes between 400 km and 40 000 km).
* Kepler equation solver (Newton iteration with Danby starter).
* Extended Kalman filter for inertial attitude estimation from a
  three-axis rate gyro, two unit-vector observations (sun + magnetometer)
  and an optional star-tracker quaternion update.
* Quaternion-feedback attitude control law (Wie-Weiss formulation) with
  reaction-wheel desaturation hooks.
* Eclipse prediction (cylindrical Earth shadow with penumbral correction).
* UTC / TAI / GPS time conversions including leap-second table.
* Sensor mis-alignment compensation (small-angle DCM).

## Building

The flight build uses the Intermetrics HAL/S-FC compiler (versions
21.6 and later) targeting the AP-101S. A host build for unit testing
is provided through the `build.sh` script which invokes the `xhalc`
cross-compiler on a UNIX workstation.

```
./build.sh release
./build.sh test
```

## Layout

```
src/compool      - global shared declarations (HAL/S COMPOOL blocks)
src/math         - vector / matrix / quaternion / angle utilities
src/orbit        - Kepler, propagation, TLE, eclipse
src/gnc          - estimator, controller, alignment
src/util         - time scale conversion, miscellaneous
src/main         - top-level driver and frame scheduler
test             - host-side unit tests
docs             - design notes
```

## Coordinate frames

Unless explicitly stated otherwise:

* `ECI` is J2000 mean equator / mean equinox.
* `ECEF` is WGS-84.
* `BODY` is the spacecraft body frame, +X forward, +Y starboard, +Z nadir
  (port-side payload deck).
* All quaternions are scalar-first, `[q0 q1 q2 q3]`, and rotate vectors
  from the body frame into the reference frame, i.e. `v_ref = q * v_body * q^-1`.

## Status

Internal use only. Not flight-qualified for crewed operations.
