# smarthome-gitops-infra

Манифесты canary-развёртывания сервиса правил «СмартДом» (вариант 40, slug `230247-v40`).
За каталогом `canary/` следит приложение Argo CD `rules-canary`.

Изменения тега образа поступают Pull Request от конвейера репозитория
[smarthome-gitops](https://github.com/Pppnasti/smarthome-gitops). Выпуск начинается только после слияния.
Стратегия Argo Rollouts: 10 % трафика, пауза 3 мин, 100 %. Откат выполняется командой `git revert`.
