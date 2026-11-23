# RosellaView: goals

RosellaView receives screen mirroring from iPhone, iPad and Mac on Fire TV devices running Vega OS. It's built on UxPlay's protocol library, with Vega-native video and audio output and a deliberately tiny React Native UI.

- **Fill the gap Vega left.** Vega can't run Android apps, so AirScreen, AirReceiver and the other receivers Fire OS owners use don't run on it. RosellaView does.
- **Mirror well:** the whole screen with its sound, in full-range colour, at low latency (D12, D13).
- **Keep the UI tiny:** the idle screen, the mirroring screen and About, nothing more (`AGENTS.md`).
- **Free to use,** with one purchase that removes the watermark (D14).
- **Open source and GPL-clean:** AGPL-3.0-or-later, every dependency built from source, and no Amazon code in our binary (D10, D16, `AGENTS.md`).
- **Private by design:** what's mirrored never leaves the home network, and diagnostics carry nothing that identifies the viewer (`docs/PRIVACY.md`).
- **Be found by Vega owners** who follow guides written for Fire OS and get stuck (#4, #6–#10).

Decisions are in `DECISIONS.md`, how the project works in `AGENTS.md`, and open work in GitHub issues.
