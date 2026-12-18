# Resume Project

Технічна документація Dash-застосунку.
## Структура додатку

```text
resume/
  app.py
  utils/
    data_loader.py
  data/
    packet_21/
      dataset.parquet
  pages/                       # page scripts directory
    resume.py                  # path = '/'
    portfolio.py               # path = '/portfolio'
    page_packet_21.py          # path = '/portfolio/page-packet_21'
  pyproject.toml
  temp/
    loader_temp.py
```

## Сторінки

| Сторінка | Маршрут | Скрипт |
|----------|---------|--------|
| HIV | `/portfolio/page-packet_21` | `pages/page_packet_21.py` |

### Схема сторінки `page-packet_21`

![Схема сторінки](assets/images/page_packet_21_layout.png)

*Рис. 1. Потік даних callback `update_area`.*
