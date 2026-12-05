# Лабораторная работа № 7. Потребление электроэнергии в Тетуане

Хаперский Кирилл Сергеевич, группа 6402

Исследую, как меняется нагрузка трёх зон Тетуана в течение суток и как средняя суточная нагрузка связана с температурой.

## Данные и DVC

Источник — [Power Consumption of Tetouan City](https://doi.org/10.24432/C5B034), A. Salam и A. El Hibaoui, UCI Machine Learning Repository, лицензия [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

В CSV 52 416 замеров каждые 10 минут с 1 января по 30 декабря 2017 года. Суммарную нагрузку рассчитываю сложением трёх показателей сети. Результаты представлены в исходной шкале UCI.

В Git записан файл `data/raw_dataset.csv.dvc` с путём, размером и хешем исходного CSV. DVC хранит сам CSV отдельно и сверяет его по хешу при восстановлении. Это позволяет воспроизводить точную версию данных без увеличения истории Git.

## Результаты

- Средняя нагрузка достигала максимума в 20:00 в будни и в выходные. Пиковое среднее в выходные оказалось на 2,6 % ниже будничного.
- По 364 полным дням корреляция Пирсона между средними температурой и нагрузкой составила 0,732. Средняя нагрузка по месяцам была самой высокой в июле. На наблюдаемую связь могут влиять сезонность и другие факторы.
- Pandas и SQLite дали одинаковые результаты для 48 групп по типу дня и часу. Четыре графика и выводы находятся в `notebooks/analysis.ipynb`.

## Воспроизведение

Нужны Python 3.12, Git и GitHub CLI с доступом к приватному репозиторию. В PowerShell выполните команды ниже. Архив из релиза `lr7-v1` содержит снимок хранилища DVC. После распаковки `dvc pull` восстановит `data/raw_dataset.csv` по хешу из указателя.

```powershell
git clone https://github.com/chupishka/isad-labs.git
cd isad-labs
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
gh release download lr7-v1 --repo chupishka/isad-labs --pattern lr7-dvc-remote.zip
.\.venv\Scripts\python.exe -m zipfile -e lr7-dvc-remote.zip .
.\.venv\Scripts\dvc.exe pull
.\.venv\Scripts\python.exe -m notebook notebooks/analysis.ipynb
```

В `analysis.ipynb` выберите **Restart Kernel and Run All Cells**. Порядок ячеек ведёт от загрузки и очистки CSV к расчётам, четырём графикам и выводам.
