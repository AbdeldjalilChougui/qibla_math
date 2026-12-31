## 0.1.1

- Fix `vincentyInverse` and `qiblaDistanceKm(method: vincenty)` throwing
  when the longitudes differ by more than 180°, which included every place
  west of about 140°W ([#1](https://github.com/AbdeldjalilChougui/qibla_math/issues/1)).
- `CircularEma` ignores NaN and infinite samples instead of returning NaN
  from then on ([#2](https://github.com/AbdeldjalilChougui/qibla_math/issues/2)).
- `initialBearing`, `qiblaBearing` and `vincentyInverse` return a bearing of 0
  for the same point also when its longitude is written with another number of
  turns ([#3](https://github.com/AbdeldjalilChougui/qibla_math/issues/3)).

## 0.1.0

- Initial release.
