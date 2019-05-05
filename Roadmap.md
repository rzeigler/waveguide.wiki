# Roadmap

## 0.4.0
- Additional queue constructs that allow blocking the producing fiber on at capacity. Current implementation drops at capacity.
- Several other waveguide modules providing APIs on top of browser and node APIs (to version independently) to validate the ergonomics of the API. Likely to be browser canvas, xhr, and node http client.
- A resource monad around bracket

## 0.5.0
- A backpressure stream abstraction

## Future
- Environment parameter (see ZIOs covariant R).
