# Tower Defense

Гра в жанрі tower defense на [Rust](https://www.rust-lang.org/) і [Bevy](https://bevyengine.org/). Мапа, шлях ворогів і місця для башт створені в редакторі [Tiled](https://www.mapeditor.org/).

**[Інтерактивна схема проєкту](https://zhenya-handziuk.github.io/tower_defense/)**: жива мапа, потік даних і код кожної системи.

## Запуск

Потрібен Rust 1.85 або новіший (edition 2024); Bevy може вимагати ще новішої версії.

```bash
git clone -b develop https://github.com/zhenya-handziuk/tower_defense.git
cd tower_defense
cargo run
```

Запускай із кореня проєкту: гра шукає мапу за відносним шляхом `assets/`.

## Керування

Клік лівою кнопкою по платформі ставить башту.

## Структура

| Шлях | Що там |
| --- | --- |
| `src/main.rs` | Увесь код гри |
| `assets/map_1_with_point.tmx` | Мапа, шлях ворогів (`EnemyPath`) і місця для башт (`Tower`) |
| `assets/tower/` | Спрайти башт |
| `docs/index.html` | Інтерактивна схема проєкту |

## Що варто доробити

- [ ] Прибирати ворогів наприкінці шляху
- [ ] Навчити башту стріляти: радіус, шкода, здоров'я ворогів
- [ ] Дати башті власний спрайт замість `tower/1.png`
- [ ] Перевіряти, що шлях у мапі не порожній
- [ ] Брати розмір мапи з файлу, а не з коду
- [ ] Розділити `main.rs` на модулі `map`, `enemy`, `tower`, `camera`
