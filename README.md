# Velvet Glitch — Multi-DAW Audio Plugin (VST3 / CLAP / AU / LV2 / VST2)

Это полноценный C++ / JUCE 7.0.12 проект аудио-плагина **Velvet Glitch** для **всех современных DAW** со всеми текущими настройками пресета **Neo-Soul Velvet**.

## Поддерживаемые DAW и форматы
| DAW | Рекомендуемый формат | Куда копировать |
|---|---|---|
| **Ableton Live** (Win / macOS / Wine 9.0) | **VST3** (macOS: AU) | Win: `C:\Program Files\Common Files\VST3\` · macOS: `~/Library/Audio/Plug-Ins/VST3/` |
| **FL Studio** (Win / macOS / Wine 9.0) | **VST3 / CLAP** | VST3 или `C:\Program Files\Common Files\CLAP\` |
| **Reaper** (Win / macOS / Linux) | **VST3 / CLAP / LV2** | Linux: `~/.vst3/`, `~/.clap/`, `~/.lv2/` |
| **Bitwig Studio** (Win / macOS / Linux) | **CLAP / VST3** | Linux: `~/.clap/` или `~/.vst3/` |
| **Logic Pro / GarageBand** (macOS) | **AU** (`.component`) | `~/Library/Audio/Plug-Ins/Components/` |
| **Cubase / Studio One / Waveform** | **VST3 / CLAP** | Стандартная папка VST3 / CLAP вашей ОС |
| **Ardour / Carla / Qtractor** (Linux) | **LV2 / VST3 / CLAP** | `~/.lv2/`, `~/.vst3/`, `~/.clap/` |
| **Renoise / LMMS (через VST2/Carla)** | **LV2 / VST2** | При добавлении `vst2_sdk/` соберётся и VST2 |

## Совместимость (Ubuntu 24.04 LTS · wine-9.0 · Mono & Stereo)
1. **Mono→Mono, Mono→Stereo, Stereo→Stereo:** корректно работает на моно-гитарных дорожках и стерео-шинах во всех DAW (отдельный буфер реверберации без алиасинга каналов).
2. **Безопасная синхронизация BPM (`getPlayHead()`):** защита от `NaN`/нулевого темпа при паузах и смене проекта.
3. **Windows VST3 / CLAP для `wine-9.0`:** JUCE 7.0.12 (GDI/Software-рендер без крашей Direct2D 1.3 / DXGI) + статический MSVC Runtime (`CMP0091 NEW` + `/MT`).
4. **Linux VST3 / CLAP / LV2:** собираются в контейнере **Ubuntu 22.04 (`glibc 2.35`)** со статическим `libgcc/libstdc++` и `-fvisibility=hidden` (совместимы с Ubuntu 24.04 `glibc 2.39` и новее).

## Важно при установке на Linux
- **VST3:** копируйте **всю папку** `Velvet Glitch.vst3/` целиком в `~/.vst3/` (если положить отдельный `.so` в `~/.vst/`, хост напишет `no plugin entrypoint`).
- **CLAP:** скопируйте `Velvet Glitch.clap` в `~/.clap/` (поддерживается Bitwig, Reaper, FL Studio, Studio One, Ardour, Waveform).
- **LV2:** скопируйте папку `Velvet Glitch.lv2/` в `~/.lv2/`.
- **VST2 (опционально):** Steinberg закрыла распространение VST2 SDK в 2018 году. Если у вас есть SDK, поместите его в `vst2_sdk/` (`vst2_sdk/pluginterfaces/vst2.x/aeffectx.h`) — CMake и GitHub Actions автоматически соберут `VelvetGlitch-Linux-VST2` и `VelvetGlitch-Windows-VST2`.
- **Ableton Live / FL Studio в `wine-9.0` / yabridge:** используйте **`VelvetGlitch-Windows-VST3-CLAP`** и копируйте папку `Velvet Glitch.vst3/` в `~/.wine/drive_c/Program Files/Common Files/VST3/` (при использовании yabridge выполните `yabridgectl sync`).
