# Meteo.KZ v2 🌩️

Қазақстанның ауа-райы мониторингі — **кеңейтілген нұсқа** қосымша вау-эффекттермен.

**v1** → https://merelymerey.github.io/meteo-kz/
**v2 Live** → https://merelymerey.github.io/meteo-kz-v2/

## 🔥 Жаңа спецэффекттер (v2-де)

| Эффект | Сипаттама |
|---|---|
| 🌧️ **Ауа-райына реактивті бөлшектер** | Жаңбыр жауса — экранда жаңбыр, қар жауса — қар, найзағай — жарқыл |
| ⏱️ **Кіру интро** | Logo pop-in + 1.4 сек splash экран |
| 🎯 **3D tilt карточкалар** | Барлық карта курсордың соңынан еңкейеді |
| 👆 **Custom cursor** | Өз градиент cursor + soft ring trail |
| 🌅 **Күн доғасы** | Күнің нақты қалпы sunrise/sunset деректері бойынша |
| 🧭 **Жел компасы** | SVG стрелка желдің бағыты бойынша айналады |
| 🔢 **Counter анимация** | Статистикалар 0→target дейін санайды |
| 📊 **Scroll progress bar** | Үстіңгі жағында gradient жолақ |
| ✨ **Hero mouse glow** | Курсордың соңынан жұмсақ glow жүреді |
| 🎨 **Animated gradient** | Тақырыптар градиенттің ішінде қозғалады |
| 🎉 **First-visit confetti** | Алғашқы кіруде конфетти атылады |
| 🕹️ **Konami code easter egg** | ↑↑↓↓←→←→BA → Retro Mode (CRT + 8-bit font) |
| 🌦️ **Emoji favicon** | Таб-иконкасы ағымдағы ауа-райына қарай өзгереді |
| 🔊 **Ambient sound** | Web Audio арқылы жаңбыр/жел жіңішкелігі |
| 📈 **Reveal on scroll** | Секциялар төменнен көтеріліп шығады |

## 🧠 Технология

- Pure HTML / CSS / JS
- Canvas API — бөлшектер, ауа-райы, конфетти
- Web Audio API — фондық дыбыс
- IntersectionObserver — scroll эффекттер
- Open-Meteo API — ауа-райы деректері

## 🚀 Іске қосу

```bash
git clone https://github.com/merelymerey/meteo-kz-v2.git
cd meteo-kz-v2
python3 -m http.server 8000
```

## 🎮 Easter Egg

Клавиатурада бас: **↑ ↑ ↓ ↓ ← → ← → B A** → Retro Mode ашылады 🕹️

## Лицензия

MIT
