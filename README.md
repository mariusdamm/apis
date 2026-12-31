# APIs

This repository contains versioned Protocol Buffer API definitions and their generated language bindings.

## Surveillance API

The `surveillance.v1` package defines radar observations.

| Field | Protobuf type | Description |
| --- | --- | --- |
| `sac` | `string` | System Area Code |
| `sic` | `uint32` | System Identification Code |
| `timestamp_unix_ms` | `int64` | UTC observation time in Unix milliseconds |
| `rho_m` | `double` | Slant range in meters |
| `theta_deg` | `double` | Measured azimuth in degrees |
| `aircraft_id` | `uint32` | 24-bit aircraft identifier (`0x000000`–`0xFFFFFF`) |
| `altitude_ft` | `int32` | Altitude above mean sea level in feet |

Source: [`surveillance/v1/surveillance.proto`](surveillance/v1/surveillance.proto)

## Go

The generated Go package is available at:

```go
import surveillancev1 "github.com/mariusdamm/apis/gen/go/surveillance/v1"
```

Example:

```go
observation := &surveillancev1.RadarObservation{
	Sac:            "001",
	Sic:            100,
	TimestampUnixMs: 1700000000000,
	RhoM:            12500,
	ThetaDeg:        45.25,
	AircraftId:      0xABCDEF,
	AltitudeFt:      32000,
}
```

## Generate bindings

Install `protoc` and `protoc-gen-go`, then run:

```sh
go generate ./surveillance/v1
```
