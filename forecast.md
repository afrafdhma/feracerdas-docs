# Evaluasi peramalan

Unit harian sintetis, seed 42, 2025. Evaluasi satu hari ke depan pada 73 hari terakhir. Model hanya melihat hari sebelumnya. MAPE mengecualikan aktual nol. Holt memakai alpha 0,3 dan beta 0,1.

| Model | MAE (unit) | MAPE (%) |
| --- | ---: | ---: |
| naive | 37.795 | 19.231 |
| moving7 | 27.299 | 13.913 |
| holt | 28.763 | 14.879 |
