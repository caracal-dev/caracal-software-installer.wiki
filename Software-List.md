# Software Catalog

Generated list of every package shipped in Caracal Software Installer's catalog. Columns describe each app's licensing, install mechanism, and supported plugin targets.

## Column key

- **Open Source** — upstream project ships under a recognized open-source license.
- **Free Version** — at least one no-cost build is available (may be a demo or feature-limited).
- **Install Mode** — `Direct` means the software can be downloaded and installed directly by the catalog. `Assisted` means you are redirected to an official site to download the software, then can right click on the downloaded file to install via Caracal's helper scripts.
- **Formats** — plugin targets installed (CLAP / VST2 / VST3 / LV2). Empty for standalone-only apps.
- **License** — SPDX-style identifier when known.
- **Version** — pinned upstream version, when the index pins one.

## DAWs

### Commercial DAWs

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Mixbus | Solid State Logic | No | No | Assisted | — | — | 11.3.0 | [link](https://www.solidstatelogic.com/products/harrison-mixbus) |
| REAPER | Cockos | No | No | Assisted | — | — | 765 | [link](https://www.reaper.fm/) |
| Renoise | Renoise | No | No | Assisted | — | — | 3.5.4 | [link](https://files.renoise.com/) |
| Bitwig Studio | Bitwig | No | No | Assisted | — | — | — | [link](https://www.bitwig.com/) |
| Tape 16 | EMR Music Group | No | No | Assisted | — | — | 0.9.310 | [link](DAW) |

### Open & Free DAWs

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Audacity | Audacity | Yes | Yes | Direct | — | [https://github.com/audacity/audacity/blob/master/LICENSE.txt](true) | 4.0.1 | [link](DAW) |
| Helio | Helio | Yes | Yes | Direct | — | — | 3.17 | [link](https://helio.fm/) |
| Shoopdaloop | Sander Vocke | Yes | Yes | Direct | — | — | 0.2.0 | [link](https://github.com/SanderVocke/shoopdaloop) |
| Stargate | Stargate | Yes | Yes | Direct | — | — | 24.02.2 | [link](https://github.com/stargatedaw/stargate) |
| LMMS | LMMS | Yes | Yes | Direct | — | [GPL-2.0](https://github.com/LMMS/lmms/blob/master/LICENSE) | 1.2.2 | [link](https://lmms.io/) |
| Zrythm | Zrythm | Yes | Yes | Direct | — | — | 1.0.0 | [link](https://www.zrythm.org/) |

## Virtual Instruments

### Open Synths

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| SunVox | Warmplace | No | Yes | Assisted | — | — | 2.1.4d | [link](https://warmplace.ru/) |
| Virtual ANS | Warmplace | No | Yes | Assisted | — | — | 3.0.4 | [link](https://warmplace.ru/) |
| Cardinal | DISTRHO | Yes | Yes | Direct | — | [GPL-3.0](https://github.com/DISTRHO/Cardinal/blob/main/LICENSE) | 26.02 | [link](https://distrho.sourceforge.io/) |
| VCV Rack 2 | VCV | Yes | Yes | Direct | — | — | 2.6.6 | [link](https://vcvrack.com/) |
| MOD Desktop | MOD Audio | Yes | Yes | Direct | — | [https://github.com/mod-audio/mod-desktop/blob/main/LICENSE](true) | 0.0.12 | [link](DAW) |
| Surge XT | Surge Synth Team | Yes | Yes | Direct | — | [GPL-3.0](https://github.com/surge-synthesizer/surge/blob/main/LICENSE) | 1.3.4 | [link](https://surge-synthesizer.github.io/) |
| Wavetable_Linux | FigBug | Yes | Yes | Direct | VST2, VST3, LV2 | [BSD](https://github.com/FigBug/Wavetable/blob/main/LICENSE) | — | [link](https://socalabs.com/) |
| OB-Xf | Surge Synth Team | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/surge-synthesizer/OB-Xf/blob/main/LICENSE) | 1.0.3 | [link](https://surge-synthesizer.github.io/) |
| Odin2 | TheWaveWarden | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://github.com/TheWaveWarden/odin2/blob/main/LICENSE) | 2.4.1 | [link](https://thewavewarden.com/pages/odin-2) |
| Actuate | ardura | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://github.com/ardura/Actuate/blob/main/LICENSE) | 1.4.5 | [link](https://github.com/ardura/Actuate) |
| Audible Planets | gregrecco67 | Yes | Yes | Direct | LV2 | [GPL-3.0](https://github.com/gregrecco67/AudiblePlanets/blob/main/LICENSE) | 1.2.3 | [link](https://github.com/gregrecco67/AudiblePlanets) |
| Chow Kick | Chowdhury DSP | Yes | Yes | Direct | CLAP, VST3, LV2 | [BSD-3-Clause](https://github.com/Chowdhury-DSP/ChowKick/blob/main/LICENSE) | 1.2.0 | [link](https://chowdsp.com/products.html#kick) |
| Fluida | brummer10 | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/brummer10/Fluida.lv2/blob/master/LICENSE) | 0.9.5 | [link](https://github.com/brummer10/Fluida.lv2) |
| Geonkick Basic | quamplex | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/quamplex/geonkick/blob/main/LICENSE) | 3.7.0 | [link](https://quamplex.com/geonkick/) |
| JC303 | midilab | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/midilab/jc303/blob/main/LICENSE) | 0.12.3 | [link](https://midilab.co/jc303/) |
| JS80P | attilammagyar | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/attilammagyar/js80p/blob/master/LICENSE) | 4.1.1 | [link](https://attilammagyar.github.io/js80p/) |
| TAL-Noisemaker | TAL Software | Yes | Yes | Direct | CLAP, VST2, VST3, LV2 | [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html) | — | [link](https://tal-software.com/) |
| Dexed | DISTRHO Ports | Yes | Yes | Direct | LV2 | [GPL-3.0](https://github.com/asb2m10/dexed/blob/master/LICENSE) | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| JuceOPL | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| OBXD | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| Vex | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| Wolpertinger | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| RipplerX | tiagolr | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/tiagolr/ripplerx/blob/master/LICENSE) | 1.5.18 | [link](https://github.com/tiagolr/ripplerx) |
| Yoshimi | Yoshimi | Yes | Yes | Direct | — | [GPL-3.0](https://github.com/Yoshimi/yoshimi/blob/master/COPYING) | 2.3.6.1 | [link](https://yoshimi.sourceforge.io/) |
| Synthv1 | rncbc | Yes | Yes | Direct | — | [GPL-2.0](https://github.com/rncbc/synthv1/blob/main/LICENSE) | — | [link](https://github.com/rncbc/synthv1/) |
| Padhv1 | rncbc | Yes | Yes | Direct | — | [GPL-2.0](https://github.com/rncbc/padthv1/blob/main/LICENSE) | — | [link](https://github.com/rncbc/padthv1/) |
| Ensoniq SD 1 | sojusrecords | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/sojusrecords/Ensoniq-SD-1-32-Voice-VST-emulation/blob/main/LICENSE) | 0.9.9 | [link](https://github.com/sojusrecords/Ensoniq-SD-1-32-Voice-VST-emulation/) |
| KR106 | kayrockscreenprinting | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/kayrockscreenprinting/ultramaster_kr106/blob/main/LICENSE) | — | [link](https://kayrock.org/kr106/) |
| TB4006 | Robot Planet | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/) |
| Suboctb | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/suboctb/src/branch/main/LICENSE) | 0.2.0 | [link](https://codeberg.org/yimrakhee/suboctb/) |
| Floe | floe audio | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/floe-audio/Floe/blob/main/LICENSES/GPL-3.0-or-later.txt) | 1.1.2 | [link](https://github.com/floe-audio/Floe/) |
| Floe | floe audio | Yes | Yes | Direct | CLAP | [GPL-3.0](https://github.com/floe-audio/Floe/blob/main/LICENSES/GPL-3.0-or-later.txt) | 1.1.2 | [link](https://github.com/floe-audio/Floe/) |
| TermenFlux | Hergezod | Yes | Yes | Direct | LV2 | [GPL-3.0](https://github.com/hergezod/TermenFlux/blob/main/LICENSE) | 0.1 | [link](https://github.com/hergezod/TermenFlux) |
| Commodore 64 SID | Socalabs | Yes | Yes | Direct | VST3, LV2 | GPL-3.0 | — | [link](https://socalabs.com/) |
| Nintendo Entertainment System RP2A03 | Socalabs | Yes | Yes | Direct | VST3, LV2 | GPL-3.0 | — | [link](https://socalabs.com/) |
| Nintendo Gameboy PAPU | Socalabs | Yes | Yes | Direct | VST3, LV2 | GPL-3.0 | — | [link](https://socalabs.com/) |
| Organ | Socalabs | Yes | Yes | Direct | VST3, LV2, CLAP | GPL-3.0 | — | [link](https://socalabs.com/) |
| Resonarium | Gabriel Soule | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/gabrielsoule/resonarium/blob/main/LICENSE) | 0.0.11 | [link](https://ccrma.stanford.edu/~gns/) |
| Six Sines | baconpaul | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://github.com/baconpaul/six-sines/blob/main/LICENSE.md) | 1.2.1 | [link](https://github.com/baconpaul/six-sines) |
| Terrain | Aaron Anderson | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://github.com/aaronaanderson/Terrain/blob/main/LICENSE) | 1.2.2 | [link](https://github.com/aaronaanderson/Terrain) |
| Verdalis Suite | Ravetracer | Yes | Yes | Direct | CLAP, VST3 | [MIT](https://verdalis.ravetracer.de/download/174/?tmstv=1790899018) | 0.24 | [link](https://verdalis.ravetracer.de/) |
| OpenSynth1 | Lets Dig | Yes | Yes | Direct | VST3 | [MIT](https://github.com/letsdig/OpenSynth1/blob/main/LICENSE) | 1.2.1 | [link](https://github.com/letsdig/OpenSynth1) |
| Piano | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-2.0](https://github.com/figbug/piano/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/synths/piano/) |
| Sega Master System SN76489 | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [LGPL-2.1](https://github.com/FigBug/SN76489/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/synths/sn76489/) |
| SFX8 | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/bfxr/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/synths/sfx8/) |
| Voc Vocal Synth | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [LGPL-2.1](https://github.com/FigBug/Voc/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/synths/voc-vocal-synth/) |
| Andes | Artem Popov | Yes | Yes | Direct | VST2 | [GPL-3.0](https://github.com/artfwo/andes/blob/HEAD/LICENSE) | 0.2 | [link](https://artfwo.github.io/andes/) |
| gRainbow | Brady Boettcher | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/bboettcher3/gRainbow/blob/HEAD/LICENSE) | 1.0.3 | [link](https://bboettcher3.github.io/grainbow) |
| OctaSine | Joakim Frostegård | Yes | Yes | Direct | CLAP, VST2 | [AGPL-3.0](https://github.com/greatest-ape/OctaSine/blob/HEAD/LICENSE) | 0.9.1 | [link](https://www.octasine.com/) |
| amsynth | Nick Dowell | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/amsynth/amsynth/blob/HEAD/LICENSE) | release-2.0.0 | [link](https://amsynth.github.io/) |
| Niner | Hyperfocus DSP | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/hyperfocusdsp/niner/blob/HEAD/LICENSE) | 1.0.1 | [link](https://hyperfocusdsp.com/plugins/niner/) |
| Jove | DatanoiseTV | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/DatanoiseTV/jove/blob/HEAD/LICENSE) | 1.1.1 | [link](https://github.com/DatanoiseTV/jove) |
| Uhhyou Plugins | ryukau | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/ryukau/VSTPlugins/blob/HEAD/LICENSE) | UhhyouPlugins0.71.0 | [link](https://ryukau.github.io/VSTPlugins/) |
| Galdr | Sognevo | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/andreademurtas/galdr/blob/HEAD/LICENSE) | 1.1.0 | [link](https://sognevo.com/galdr/) |
| Overtonium | Dehli Musikk | Yes | Yes | Direct | VST3, LV2, VST2 | [AGPL-3.0](https://github.com/benjamindehli/overtonium/blob/HEAD/LICENSE) | 1.10.1 | [link](https://www.dehlimusikk.no/en/products/overtonium/) |
| Simple303 | Fadedlimes | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/Fadedlimes/Simple303/blob/HEAD/LICENSE) | 1.0.0 | [link](https://github.com/Fadedlimes/Simple303) |
| MechanOdd | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/MechanOdd/blob/HEAD/LICENSE) | 0.3.1 | [link](https://fx-mechanics.com/plugins.html) |
| Image-In | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/Image-In/blob/HEAD/LICENSE) | 0.2 | [link](https://fx-mechanics.com/plugins.html) |
| Lorenz | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/Lorenz/blob/HEAD/LICENSE) | 0.1.1 | [link](https://fx-mechanics.com/plugins.html) |
| ModalDish | FX-Mechanics | Yes | Yes | Direct | VST3 | [AGPL-3.0](https://github.com/odoare/ModalDish/blob/HEAD/LICENSE) | 0.1.0 | [link](https://fx-mechanics.com/plugins.html) |
| Monique Monosynth | Surge Synth Team | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/surge-synthesizer/monique-monosynth/blob/HEAD/LICENSE) | Nightly | [link](https://surge-synth-team.org/monique/) |
| TetraOP | TiagoLr | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/tiagolr/tetraop/blob/HEAD/LICENSE) | 1.0.3 | [link](https://github.com/tiagolr/tetraop) |
| GranularEncoder | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-GranularEncoder) |
| setBfree | x42 | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/pantherb/setBfree/blob/HEAD/LICENSE) | — | [link](https://x42-plugins.com/x42/setBfree) |

### Commercial Instruments

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| TAL-J-8X | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TAL-Pha | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TAL-J-8 | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TAL-U-No-LX-V2 | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TAL-BassLine-101 | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TAL-Mod | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| Zebralette | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/zebra2/) |
| Podolski | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/podolski/) |
| Triple Cheese | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/triplecheese/) |
| TyrellN6 | u-he | No | Yes | Assisted | VST2 | — | — | [link](https://u-he.com/products/tyrelln6/) |
| Bass Drop | Ablaze | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://www.ablazeaudio.com/freebies) |
| Snare Bomb | Ablaze | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://www.ablazeaudio.com/freebies) |
| Cetone333 | AnClark | No | Yes | Assisted | VST3, LV2, CLAP | — | — | [link](https://github.com/AnClark/Cetone033) |
| CetoneSynthLight | AnClark | No | Yes | Assisted | VST3, LV2, CLAP | — | — | [link](https://github.com/AnClark/CetoneSynthLight) |
| Minaton-XT | AnClark | No | Yes | Assisted | VST3, LV2, CLAP | — | — | [link](https://github.com/AnClark/Minaton-XT) |
| EXC!TE CYMBAL | C.H.A.I.R. | No | Yes | Assisted | VST3 | — | — | [link](https://www.chair.audio/product/excte-cymbal/) |
| EXC!TE SNARE DRUM | C.H.A.I.R. | No | Yes | Assisted | VST3 | — | — | [link](https://www.chair.audio/product/excite_snare_drum/) |
| Pivot-Lite | Fors | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://fors.fm/pivot) |
| Junior-Lite | Fors | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://fors.fm/junior) |
| GSinth | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gsinth.htm) |
| GSinth2 | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gsinth2.htm) |
| VSTSID | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/vstsid) |
| Reecer | Kreuzberg Audio | No | Yes | Assisted | VST3 | — | — | [link](https://kreuzberg-audio.com/downloads/reecer-synthesizer-public-beta/) |
| StudioHum | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/studiohum) |
| X-Or | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/xor) |
| Integrate | Nakst | No | Yes | Assisted | CLAP | — | — | [link](https://nakst.gitlab.io/integrate/) |
| Apricot | Nakst | No | Yes | Assisted | CLAP | — | — | [link](https://nakst.gitlab.io/apricot/) |
| Fluctus | Nakst | No | Yes | Assisted | CLAP | — | — | [link](https://nakst.gitlab.io/fluctus/) |
| Regency | Nakst | No | Yes | Assisted | CLAP | — | — | [link](https://nakst.gitlab.io/regency/) |
| ExtraBold | Nakst | No | Yes | Assisted | CLAP | — | — | [link](https://nakst.gitlab.io/extrabold/) |
| sforzando | Plogue | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://www.plogue.com/products/sforzando.html) |
| Identity | SocaLabs | No | Yes | Assisted | LV2, VST3, CLAP | — | — | [link](https://socalabs.com/synths/identity/) |
| TAL-U-NO-LX | TAL Software | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://tal-software.com/products/tal-u-no-lx) |
| Hive 2 | u-he | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://u-he.com/products/hive/) |
| Diva | u-he | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://u-he.com/products/diva/) |
| Zebra Legacy | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/zebra-legacy/) |
| Repro-1 / Repro-5 | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/repro/) |
| Bazille | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/bazille/) |
| Ace | u-he | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://u-he.com/products/ace/) |
| Beatzille | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/beatzille/) |
| BazilleCM | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/bazillecm/) |
| ZebraCM | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/zebracm/) |
| Filterscape | u-he | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://u-he.com/products/filterscape/) |
| Zebralette 3 | u-he | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://u-he.com/products/freeware/zebralette3/) |
| Zebra 3 | u-he | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://u-he.com/products/synths/zebra3/) |
| Aether Drift | Uryan Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.uryanmodular.com/aether-drift) |
| Elysa Morph | Uryan Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.uryanmodular.com/elysa-morph) |
| Nythera Corda | Uryan Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.uryanmodular.com/nythera-corda) |
| Vaelyra Stryn | Uryan Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.uryanmodular.com/vaelyra-stryn) |
| Waelar | Uryan Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.uryanmodular.com/waelar-v2) |
| VST Speek | Wavosaur | No | Yes | Assisted | VST2 | — | — | [link](https://blog.wavosaur.com/vst-speek-beta-for-linux/) |
| Charlatan | BlauKraut Engineering | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://blaukraut.info/) |

### Samplers & Players

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Decent Sampler | Decent Samples | No | Yes | Assisted | — | — | 1.18.1 | [link](https://cdn.decentsamples.com/) |
| Samplv1 | rncbc | Yes | Yes | Direct | — | [GPL-2.0](https://github.com/rncbc/samplv1/blob/main/LICENSE) | — | [link](https://github.com/rncbc/samplv1/) |
| LooperPedal | rbmannchued | Yes | Yes | Direct | LV2 | [GPL-3.0](https://github.com/rbmannchued/LooperPedal/blob/main/LICENSE) | 0.1.0 | [link](https://github.com/rbmannchued/LooperPedal/) |
| Loopino (CLAP) | brummer10 | Yes | Yes | Direct | CLAP | — | 0.9.6 | [link](true) |
| Ami Sampler | astriiddev | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/astriiddev/Ami-Sampler-VST/blob/master/LICENSE) | 0.7.2 | [link](https://github.com/astriiddev/Ami-Sampler-VST) |
| Just a Sample | BOBONA | Yes | Yes | Direct | VST3 | [MIT](https://github.com/BOBONA/Just-a-Sample/blob/master/LICENSE) | 1.3.2 | [link](https://bobona.github.io/just-a-sample/) |
| Loopino (VST2) | brummer10 | Yes | Yes | Direct | VST2 | — | 0.9.6 | [link](true) |
| TAL-Sampler | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| Jali | hergezod | Yes | Yes | Direct | VST3 | [MIT](https://github.com/hergezod/Jali/blob/main/LICENSE) | 0.1 | [link](https://github.com/hergezod/Jali) |
| GRNi | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/grni) |
| Sitala | Decomposer | No | Yes | Assisted | VST2 | — | — | [link](https://decomposer.de/sitala/) |
| TX16Wx | CWITEC AB | No | Yes | Assisted | CLAP, VST2, VST3 | — | — | [link](https://www.tx16wx.com/) |

### Drums & Percussion

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| jDrummer | jmantra | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/jmantra/jdrummer/blob/main/LICENSE) | — | [link](https://github.com/jmantra/jdrummer/) |
| Drumkv1 | rncbc | Yes | Yes | Direct | — | [GPL-2.0](https://github.com/rncbc/drumkv1/blob/main/LICENSE) | — | [link](https://github.com/rncbc/drumkv1/) |
| Drum Locker | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/) |
| AVL Drumkits | x42 | Yes | Yes | Direct | LV2 | — | 0.7.4 | [link](https://x42-plugins.com/x42/x42-avldrums) |
| TAL-Drum | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| Drumlabooh | Petr Semiletov | Yes | Yes | Direct | LV2, VST3 | — | 12.2.0 | [link](https://github.com/psemiletov/drumlabooh) |
| Drum Groove Pro | InToEtherion | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/InToEtherion/DrumGroovePro/blob/main/LICENSE) | 01.0.0 | [link](https://github.com/InToEtherion/DrumGroovePro/) |
| Black Widow Drums | odoare | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/FxmeSampler/blob/main/LICENSE) | 0.1 | [link](https://fx-mechanics.com/) |

## Effects

### Amp & Guitar

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Amp Locker | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/) |
| BYOD | Chowdhury DSP | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/Chowdhury-DSP/BYOD/blob/main/LICENSE) | 1.3.0 | [link](https://chowdsp.com/) |
| Neural Amp Modeler | Mike Oliphant | Yes | Yes | Direct | LV2 | [MIT](https://github.com/sdatkinson/NeuralAmpModelerPlugin/blob/main/LICENSE) | 0.1.9 | [link](https://www.neuralampmodeler.com/) |
| AIDA-X | AidaDSP | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/AidaDSP/AIDA-X/blob/main/LICENSE) | 1.1.0 | [link](https://aida-x.cc/) |
| NeAmpMod The Tweed | danielwray | Yes | Yes | Direct | CLAP | [GPL-3.0](https://github.com/danielwray/neampmod-the-tweed/blob/main/LICENSE) | 2.0.1 | [link](https://github.com/danielwray/neampmod-the-tweed/) |
| Chow Centaur | Chowdhury DSP | Yes | Yes | Direct | VST3, LV2 | [BSD](https://github.com/jatinchowdhury18/KlonCentaur/blob/master/LICENSE) | 1.4.0 | [link](https://github.com/jatinchowdhury18/KlonCentaur) |
| Ratatouille | brummer10 | Yes | Yes | Direct | LV2 | [BSD](https://github.com/brummer10/Ratatouille.lv2/blob/main/LICENSE) | 0.9.11 | [link](https://github.com/brummer10/Ratatouille.lv2) |
| Tone3000 | Tone3000 | Yes | Yes | Direct | CLAP, VST3, LV2 | [MIT](https://github.com/tone-3000/tone3000-plugin/blob/main/LICENSE) | 0.0.2 | [link](https://www.tone3000.com/plugin) |
| Guitarix | brummer10 | Yes | Yes | Direct | LV2 | [GPL-2.0+](https://github.com/brummer10/guitarix/blob/trunk/COPYING) | 0.47.0 | [link](https://guitarix.org/) |
| NeuralRack | brummer10 | Yes | Yes | Direct | CLAP | [BSD-3-Clause](https://github.com/brummer10/NeuralRack/blob/main/LICENSE) | 0.3.3 | [link](https://github.com/brummer10/NeuralRack) |
| The Victor | danielwray | Yes | Yes | Direct | CLAP | [GPL-3.0](https://github.com/danielwray/neampmod-the-victor/blob/main/LICENSE) | 2.2.0 | [link](https://github.com/danielwray/neampmod-the-victor) |
| TS-M1N3 | GuitarML | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/GuitarML/TS-M1N3/blob/main/LICENSE.txt) | 1.2.0 | [link](https://github.com/GuitarML/TS-M1N3) |
| Chameleon | GuitarML | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/GuitarML/Chameleon/blob/main/LICENSE.txt) | 1.2.0 | [link](https://github.com/GuitarML/Chameleon) |
| SmartAmp | GuitarML | Yes | Yes | Direct | VST3, LV2 | [Apache-2.0](https://github.com/GuitarML/SmartGuitarAmp/blob/main/LICENSE.txt) | 1.3 | [link](https://github.com/GuitarML/SmartGuitarAmp) |
| SmartPedal | GuitarML | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/GuitarML/SmartGuitarPedal/blob/master/LICENSE.txt) | 1.5 | [link](https://github.com/GuitarML/SmartGuitarPedal) |
| Proteus | GuitarML | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/GuitarML/Proteus/blob/main/LICENSE.txt) | 1.2 | [link](https://github.com/GuitarML/Proteus) |
| EpochAmp | GuitarML | No | Yes | Assisted | VST3, LV2 | — | 1.0 | [link](https://github.com/GuitarML/Releases) |
| NeuralPi | GuitarML | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/GuitarML/NeuralPi/blob/main/LICENSE.txt) | 1.3.0 | [link](https://github.com/GuitarML/NeuralPi) |
| The Prince | GuitarML | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/GuitarML/PrincePedal/blob/main/LICENSE.txt) | 1.0 | [link](https://github.com/GuitarML/PrincePedal) |
| Fire | jerryuhoo | Yes | Yes | Direct | CLAP, VST3 | [AGPL-3.0](https://github.com/jerryuhoo/Fire/blob/master/LICENSE.md) | 1.5.0 | [link](https://github.com/jerryuhoo/Fire) |
| PeakEater | vvvar | Yes | Yes | Direct | CLAP, LV2, VST3 | [GPL-3.0](https://github.com/vvvar/PeakEater/blob/master/LICENSE.md) | 0.8.2 | [link](https://github.com/vvvar/PeakEater) |
| Plasma | Dimethoxy | Yes | Yes | Direct | LV2, VST3 | [AGPL-3.0](https://github.com/Dimethoxy/Plasma/blob/main/LICENSE) | 1.2.1 | [link](https://github.com/Dimethoxy/Plasma) |
| Setekh | fullfxmedia | Yes | Yes | Direct | CLAP | [GPL-3.0](https://github.com/fullfxmedia/setekh/blob/main/LICENSE) | 1.0.13 | [link](https://github.com/fullfxmedia/setekh) |
| NoAmp Low Rider DI | tehguitarist | Yes | Yes | Direct | VST3 | [AGPL-3.0](https://github.com/tehguitarist/NoAmp-Low-Rider-DI/blob/main/LICENSE) | 1.0.2 | [link](https://github.com/tehguitarist/NoAmp-Low-Rider-DI) |
| Obsidian B7000 | tehguitarist | Yes | Yes | Direct | VST3 | [AGPL-3.0](https://github.com/tehguitarist/Obsidian-B7000/blob/main/LICENSE) | 1.0.2 | [link](https://github.com/tehguitarist/Obsidian-B7000) |
| STR-X | Arboreal Audio | Yes | Yes | Direct | VST3, CLAP, LV2, VST2 | [GPL-3.0](https://github.com/ArborealAudio/STR-X/blob/HEAD/LICENSE) | 1.2.1 | [link](https://arborealaudio.com/plugins/str-x/) |
| Lupex | Mauro Cosentino | Yes | Yes | Direct | VST3 | [MIT](https://github.com/maurocosentino/lupex-analog-delay/blob/HEAD/LICENSE) | 1.1.0 | [link](https://github.com/maurocosentino/lupex-analog-delay) |
| Gjalla | Sognevo | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/andreademurtas/gjalla/blob/HEAD/LICENSE) | 1.0.0 | [link](https://sognevo.com/gjalla/) |
| Altar | iamlamprey | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/iamlamprey/altar/blob/HEAD/LICENSE) | 0.4.1 | [link](https://iamlamprey.com/) |
| AmpForge | Atakan Unsever | Yes | Yes | Direct | VST3, CLAP, LV2, VST2 | [GPL-3.0](https://github.com/Loursy/AmpForge/blob/HEAD/LICENSE) | 0.4.0 | [link](https://github.com/Loursy/AmpForge) |
| NAM-Plug | Fabio Lima | Yes | Yes | Direct | CLAP | [GPL-3.0](https://github.com/fabiohl/NAM-Plug/blob/HEAD/LICENSE) | 0.8.0 | [link](https://github.com/fabiohl/NAM-Plug) |
| Berry Amp | Audio Assault | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://audioassault.mx/product/berry_amp) |
| Duality EX | Audio Assault | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://audioassault.mx/) |
| Snapshot Player | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/snapshotplayer) |
| neurontube: debut | audiosingularity | No | Yes | Assisted | VST3 | — | — | [link](https://audiosingularity.com/product/neurontube-debut/) |
| TubePreamp | DDMF | No | Yes | Assisted | VST3 | — | — | [link](https://ddmf.eu/phi-L-Audio-Tube-Preamp/) |
| GMonoBass | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gmonobass.htm) |
| The Comet Tail | StompTones | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://stomptones.gumroad.com/l/TheCometTail) |
| The Void Dweller | StompTones | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://stomptones.gumroad.com/l/VoidDweller) |
| TL BassDrive | ToneLib | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tonelib.net/tl-bassdrive.html) |
| TL TubeWarmth | ToneLib | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tonelib.net/tl-tubewarmth.html) |
| Jigsaw | Tweakbench | No | Yes | Assisted | CLAP, VST3, LV2 | — | — | [link](https://www.tweakbench.com/products/jigsaw) |
| EvergreenBit Crusher | Warmth | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://warmth.dev/products/evergreen) |
| springs | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/springs/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/springs) |
| distb | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/distb/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/distb) |
| ampb | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/ampb/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/ampb) |
| ampg | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/ampg/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/ampg) |
| fuzzb | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/fuzzb/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/fuzzb) |
| letsdist | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/letsdist/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/letsdist) |
| smallmuffin | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/smallmuffin/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/smallmuffin) |
| crushfuzz | yimrakhee | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://codeberg.org/yimrakhee/crushfuzz/src/branch/main/LICENSE) | — | [link](https://codeberg.org/yimrakhee/crushfuzz) |
| Numa Player | Studiologic | No | Yes | Assisted | VST3 | — | — | [link](https://www.studiologic-music.com/products/numaplayer/) |
| The Great Escape | Musical Entropy | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://www.musicalentropy.com/TheGreatEscape.html) |

### Mixing & Channel Strip

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Mix Locker | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/) |
| ACMT Plugin Suite | ACMT | No | Yes | Assisted | VST3 | — | — | [link](https://www.acmt.co.uk/products/download-acmt-essential/) |
| The Trick | Mouse Plugins | No | Yes | Assisted | VST3 | — | 1.0.0 | [link](https://mouseplugins.com/) |
| Polarity | Polarity | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://polarity.me/) |
| NineStrip | blablack | Yes | Yes | Direct | VST3, LV2 | [AGPL-3.0](https://github.com/blablack/nine-strip/blob/main/LICENSE) | 0.1.1 | [link](https://github.com/blablack/nine-strip/) |
| LUFS Meter | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| Luftikus | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| ZL Compressor | ZL Audio | Yes | Yes | Direct | VST3, LV2 | — | 0.5.0 | [link](https://github.com/ZL-Audio/ZLCompressor) |
| ZL Equalizer 2 | ZL Audio | Yes | Yes | Direct | VST3, LV2 | — | 1.1.1 | [link](https://github.com/ZL-Audio/ZLEqualizer) |
| 4K EQ | dusk audio | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/dusk-audio/dusk-audio-plugins/blob/main/LICENSE) | 1.0.10 | [link](https://dusk-audio.github.io/) |
| Multi Comp | dusk audio | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/dusk-audio/dusk-audio-plugins/blob/main/LICENSE) | 1.2.9 | [link](https://dusk-audio.github.io/) |
| Multi Q | dusk audio | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/dusk-audio/dusk-audio-plugins/blob/main/LICENSE) | 0.10.4 | [link](https://dusk-audio.github.io/) |
| TAL-EQ | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TDR Infrasonic | Tokyo Dawn Labs | No | No | Assisted | VST3 | — | — | [link](https://www.tokyodawn.net/tdr-infrasonic/) |
| TDR Elliptical | Tokyo Dawn Labs | No | No | Assisted | VST3 | — | — | [link](https://www.tokyodawn.net/tdr-elliptical/) |
| TDR Ultrasonic | Tokyo Dawn Labs | No | No | Assisted | VST3 | — | — | [link](https://www.tokyodawn.net/tdr-ultrasonic/) |
| TDR Arbiter | Tokyo Dawn Labs | No | No | Assisted | VST3 | — | — | [link](https://www.tokyodawn.net/tdr-arbiter/) |
| TDR Limiter 6 GE | Tokyo Dawn Labs | No | No | Assisted | VST3 | — | — | [link](https://www.tokyodawn.net/tdr-limiter6-ge/) |
| TDR Prism | Tokyo Dawn Labs | No | Yes | Assisted | VST3 | — | — | [link](https://www.tokyodawn.net/tdr-prism/) |
| WSTD MSEQ | Wasted Audio | Yes | Yes | Direct | VST3, LV2, CLAP | GPL-3.0 | — | [link](https://wasted.audio/software/wstd_mseq) |
| Legend Channel | PAA Audio | No | No | Assisted | VST3 | — | — | [link](https://paa-audio.de/plugins/legend-channel) |
| Not Another Glue-Comp | PAA Audio | No | No | Assisted | VST3 | — | — | [link](https://paa-audio.de/plugins/not-another-glue-comp) |
| ToneShiftEQ | Hermann | Yes | Yes | Direct | LV2 | [BSD 3 Clause](https://github.com/brummer10/ToneShiftEQ/blob/main/LICENSE) | 0.4.0 | [link](https://github.com/brummer10/ToneShiftEQ) |
| APU Loudness Meter | APU Software | No | Yes | Assisted | VST3 | — | 5.6.2 | [link](https://apu.software/download/#ref-meter) |
| APU Loudness Leveler | APU Software | No | No | Assisted | VST3 | — | 5.6.2 | [link](https://apu.software/download/#ref-leveler) |
| APU Loudness Compressor | APU Software | No | No | Assisted | VST3 | — | 5.6.2 | [link](https://apu.software/download/#ref-compressor) |
| APU Loudness Limiter | APU Software | No | No | Assisted | VST3 | — | 5.6.2 | [link](https://apu.software/download/#ref-limiter) |
| Lamb | magnetophon | Yes | Yes | Direct | CLAP, VST3 | [AGPL-3.0](https://github.com/magnetophon/lamb-rs/blob/main/LICENSE.md) | 2.1.0 | [link](https://github.com/magnetophon/lamb-rs) |
| Squeezer | mzuther | Yes | Yes | Direct | VST2 | [GPL-3.0](https://github.com/mzuther/Squeezer/blob/master/LICENSE) | 2.5.4 | [link](https://github.com/mzuther/Squeezer) |
| Ross Vu | Rick Rossetti | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/RickRossati/ross-vu/blob/master/LICENSE.txt) | 1.4.1 | [link](https://github.com/RickRossati/ross-vu) |
| Open Audio Analyzer | JonasGrunau | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/JonasGrunau/open_audio_analyzer/blob/main/LICENSE) | 0.15 | [link](https://open-audio-analyzer.com/) |
| Compressor | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/compressor/) |
| Gate | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/gate/) |
| Limiter | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/limiter/) |
| Versatile Compressor | AP Mastering | Yes | Yes | Direct | VST3 | [BSD (modified)](https://github.com/apmastering/APComp/blob/HEAD/LICENSE) | 1 | [link](https://apmastering.com/plugins/versatile-compressor) |
| Wolf Spectrum | Wolf Plugins | Yes | Yes | Direct | LV2, VST2 | [GPL-3.0](https://github.com/wolf-plugins/wolf-spectrum/blob/HEAD/LICENSE) | 1.0.0 | [link](https://github.com/wolf-plugins/wolf-spectrum) |
| ZL Spectrum Equalizer | ZL Audio | Yes | Yes | Direct | VST3, LV2, VST2 | [AGPL-3.0](https://github.com/ZL-Audio/ZLSpectrumEqualizer/blob/HEAD/LICENSE) | 0.1.1 | [link](https://zl-audio.github.io/plugins/zlspeceq/) |
| Scrollscope | Ardura | Yes | Yes | Direct | VST3, CLAP | [None](https://github.com/ardura/Scrollscope/blob/HEAD/LICENSE) | 1.4.3 | [link](https://github.com/ardura/Scrollscope) |
| Subhoofer | Ardura | Yes | Yes | Direct | VST3, CLAP | [None](https://github.com/ardura/Subhoofer/blob/HEAD/LICENSE) | 2.2.3 | [link](https://github.com/ardura/Subhoofer) |
| Kholors Station | Quentin Faidide | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/QuentinFAIDIDE/KholorsStation/blob/HEAD/LICENSE) | 1.27.1 | [link](https://github.com/QuentinFAIDIDE/KholorsStation) |
| ConsoleX2 | Airwindows | Yes | Yes | Direct | VST3, CLAP | [MIT](https://github.com/airwindows/ConsoleX2Pre/blob/HEAD/LICENSE) | 0.0.2 | [link](https://www.airwindows.com/consolex2/) |
| CTAG Dynamic Range Compressor | p-hlp | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/BillyDM/CTAGDRC/blob/HEAD/LICENSE) | 1.1.0 | [link](https://github.com/BillyDM/CTAGDRC) |
| ZeroLimit | Jun Murakami | Yes | Yes | Direct | VST3, CLAP, LV2, VST2 | [AGPL-3.0](https://github.com/Jun-Murakami/ZeroLimit/blob/HEAD/LICENSE) | 1.1.7 | [link](https://jun-murakami.web.app/apps/zerolimit) |
| TinyVU | Jun Murakami | Yes | Yes | Direct | VST3, CLAP, LV2, VST2 | [AGPL-3.0](https://github.com/Jun-Murakami/TinyVU/blob/HEAD/LICENSE) | 1.0.6 | [link](https://jun-murakami.web.app/apps/tinyvu) |
| wayq | Way Music | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/rcrath/wayq/blob/HEAD/LICENSE) | 1.0.0 | [link](https://way.net/wayq/) |
| s(M)exoscope | Matthijs Hollemans | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/hollance/sMexoscope/blob/HEAD/LICENSE) | 1.0.2 | [link](https://github.com/hollance/sMexoscope) |
| Gala | Sognevo | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/andreademurtas/gala/blob/HEAD/LICENSE) | 1.1.0 | [link](https://sognevo.com/gala/) |
| ABC Ear Trainer | bogggare567 | Yes | Yes | Direct | VST3 | [Own licence](https://github.com/bogggare567/abcTrain/blob/HEAD/LICENSE) | 2.0.1 | [link](https://github.com/bogggare567/abcTrain) |
| FreeEQ8 | GareBear99 | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/GareBear99/FreeEQ8/blob/HEAD/LICENSE) | 2.3.1 | [link](https://github.com/GareBear99/FreeEQ8) |
| WetCompressor | WET VST | Yes | Yes | Direct | VST3 | [MIT](https://github.com/yonie/WetCompressor/blob/HEAD/LICENSE) | 1.1.1 | [link](https://wetvst.com/#plugins) |
| WetEQ | WET VST | Yes | Yes | Direct | VST3 | [MIT](https://github.com/yonie/WetEQ/blob/HEAD/LICENSE) | 1.2.1 | [link](https://wetvst.com/#plugins) |
| RhyGa | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/RhyGa/blob/HEAD/LICENSE) | 0.2 | [link](https://fx-mechanics.com/plugins.html) |
| Booster | Ablaze | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://www.ablazeaudio.com/freebies) |
| ACM210 Graphical EQ | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm210/index.html) |
| ACM210X1 Graphical EQ | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm210x1/index.html) |
| ACM-2A Program EQ | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm-2a/index.html) |
| ACM-5A Mid-Range EQ | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm-5a/index.html) |
| ACM500 Channel EQ | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm500/index.html) |
| ACM500A Console Channel EQ | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm500a/index.html) |
| ACM70 Vintage Limiter | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm70/index.html) |
| ACM510 Channel Compressor | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm510/index.html) |
| ACM510A Console Channel Dynamics | ACMT | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.acmt.co.uk/products/download-acm510a/index.html) |
| ACM70SA Vintage Limiter | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm70sa/index.html) |
| ACM-2SA Vintage Program EQ | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm-2sa/index.html) |
| ACM-5SA Vintage Mid-Range EQ | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm-5sa/index.html) |
| ACM500X1 Channel EQ | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm500x1/index.html) |
| ACM500XA Console Channel EQ | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm500xa/index.html) |
| ACM500XB Console Channel EQ | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm500xb/index.html) |
| ACM510X1 Channel Compressor | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm510x1/index.html) |
| ACM510XA Console Channel Dynamics | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm510xa/index.html) |
| ACM520X1 Stereo Bus Compressor | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm520x1/index.html) |
| ACM76SA Vintage FET Compressor | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm76sa/index.html) |
| Compez | AnClark | No | Yes | Assisted | VST3, LV2, CLAP | — | — | [link](https://github.com/AnClark/Comprez) |
| Saturation | AP Mastering | Yes | Yes | Direct | VST3 | [BSD (modified)](https://github.com/apmastering/Saturation/blob/HEAD/LICENSE) | — | [link](https://apmastering.com/plugins/saturation) |
| Saturation Reverser | AP Mastering | No | Yes | Assisted | VST3 | — | — | [link](https://apmastering.com/plugins/reverser) |
| APU Spectrum Analyzer | APU Software | No | Yes | Assisted | VST3 | — | — | [link](https://apu.software/spectrum/) |
| atkSpeechLimiter | atkAudio | No | Yes | Assisted | VST3 | — | — | [link](https://www.atkaudio.com/products/atkspeechlimiter) |
| IQ 505 | Audio Assault | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://audioassault.mx/) |
| XCTR | Audio Assault | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://audioassault.mx/) |
| Channel551 | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/Channel551) |
| Equalizer551 | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/Equalizer551) |
| Compressor551 | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/Compressor551) |
| Head Crusher | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/Head_Crusher) |
| RM-2 | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/RM-2) |
| Evil Otto | Audio Damage | No | Yes | Assisted | CLAP, VST3, LV2 | — | — | [link](https://www.audiodamage.com/pages/evil-otto) |
| RoughRider3 | Audio Damage | No | Yes | Assisted | CLAP, VST2, VST3, LV2 | — | — | [link](https://www.audiodamage.com/pages/roughrider3) |
| Blindfold EQ | AudioThing | No | Yes | Assisted | CLAP, VST3, VST2 | — | — | [link](https://www.audiothing.net/effects/blindfold-eq/) |
| Big Max Zero | Big Man Labs | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://www.bigman-labs.com/products/big-max-zero/) |
| occularScope | Bom Shanka Machines | No | Yes | Assisted | VST2 | — | — | [link](https://bomshankamachin.es/plugins/occularScope) |
| POP Sound Shaper  | Cut Through Recordings | Yes | Yes | Direct | LV2, VST3, VST2 | [GPL-3.0](https://github.com/ctrecordings/POPSoundShaper/blob/HEAD/LICENSE) | — | [link](https://cutthroughrecordings.com/products/pop-sound-shaper) |
| Tiny-Caterpillar | Darkpalace Studio | No | Yes | Assisted | CLAP, VST3, LV2 | — | — | [link](https://darkpalace.studio/products/caterpillar/) |
| IIEQ | DDMF | No | Yes | Assisted | VST3 | — | — | [link](https://ddmf.eu/freeware/) |
| ColourEQ | DDMF | No | Yes | Assisted | VST3 | — | — | [link](https://ddmf.eu/freeware/) |
| GComp | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gcomp.htm) |
| GComp2 | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gcomp2.htm) |
| GGate | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/ggate.htm) |
| GMax | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gmax.htm) |
| GMulti | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gmulti.htm) |
| GTune | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gtune.htm) |
| MultiBandCompressor | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-MultiBandCompressor) |
| EnergyVisualizer | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-EnergyVisualizer) |
| Darvaza | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/darvaza) |
| MagnaValve | Insert Audio | No | Yes | Assisted | VST3 | — | — | [link](https://store.insertapp.io/plugins#magnavalve) |
| Battle Compressor | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/) |
| Hyperion EQ | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/hyperion_eq/) |
| Quick Meter | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/quick_meter/) |
| PodCast Helper | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/podcast_helper/) |
| DarkQ FREE | Maniac Audio | No | Yes | Assisted | VST3 | — | — | [link](https://maniacaudiovst.com/product/darkq-free/) |
| Tight Low End | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/tight-low-end/) |
| Super Saturator | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/super-saturator/) |
| Quick Chain | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/quick-chain/) |
| Violet Crown | M Media Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.mmediaaudio.com/plugins/violet-crown/) |
| Volume Dealer | M Media Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.mmediaaudio.com/plugins/volume-dealer/) |
| Mastino 60 | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/mastino-60) |
| HysteresisShaper | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/hysteresisshaper) |
| DeepFryer | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/deepfryer) |
| GlassBreaker EQ | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/glassbreakereq) |
| Smith Island EQ | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/glassbreakereq) |
| Cambridge Channel Strip | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/cambridge-channel-strip) |
| Cambridge Bus Compressor | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/cambridge-bus-comp) |
| American FET | PAA Audio | No | Yes | Assisted | VST3 | — | — | [link](https://paa-audio.de/plugins/american-fet) |
| Polarity-MD | Polarity | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://polarity.productions/polarity-md/) |
| Polarity-Glue | Polarity | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://polarity.productions/polarity-glue/) |
| Yamatube Free | Smao Lab | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://smaolab.org/) |
| Akira-Tube Free | Smao Lab | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://smaolab.org/) |
| Bitter | Stillwell Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://www.stillwellaudio.com/plugins/bitter/) |
| VLA-One - Voice Levelling Amplifier | Studio9 Plugins | No | Yes | Assisted | VST3 | — | — | [link](https://recordingstudio9.com/vla-one-voice-levelling-amplifier/) |
| G-Bus Compressor | Studio9 Plugins | No | Yes | Assisted | VST3 | — | — | [link](https://recordingstudio9.com/g-bus-compressor/) |
| Crest Factor 9 | Studio9 Plugins | No | Yes | Assisted | VST3 | — | — | [link](https://recordingstudio9.com/crest-factor-9/) |
| GonioMeter | Toneboosters | No | Yes | Assisted | VST2, VST3 | — | — | [link](https://toneboosters.com/tb_goniometer_v1.html) |
| Spectrogram | Toneboosters | No | Yes | Assisted | VST2, VST3 | — | — | [link](https://toneboosters.com/tb_spectrogram_v1.html) |
| TL EasyComp | ToneLib | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tonelib.net/plugins/tl-easycomp.html) |
| TL BaxEQ | ToneLib | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tonelib.net/plugins/tl-bax-eq.html) |
| Presswerk | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/presswerk/) |
| Satin | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/satin/) |
| Digital Peak Limiter | x42 | Yes | Yes | Direct | LV2 | [GPL-3.0](https://github.com/x42/dpl.lv2/blob/HEAD/LICENSE) | — | [link](https://x42-plugins.com/x42/x42-limiter) |
| Compressor | x42 | Yes | Yes | Direct | LV2 | [GPL-3.0](https://github.com/x42/darc.lv2/blob/HEAD/LICENSE) | — | [link](https://x42-plugins.com/x42/x42-compressor) |
| Meter Collection | x42 | No | Yes | Assisted | LV2 | — | — | [link](https://x42-plugins.com/x42/x42-meters) |
| Equalizer | x42 | No | Yes | Assisted | LV2 | — | — | [link](https://x42-plugins.com/x42/x42-eq) |
| Instrument Tuner | x42 | No | Yes | Assisted | LV2 | — | — | [link](https://x42-plugins.com/x42/x42-tuner) |
| Oscilloscope | x42 | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/x42/sisco.lv2/blob/HEAD/LICENSE) | — | [link](https://x42-plugins.com/x42/x42-scope) |
| Spectr | x42 | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/x42/spectra.lv2/blob/HEAD/LICENSE) | — | [link](https://x42-plugins.com/x42/x42-spectra) |
| Curvessor | unevens | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://github.com/unevens/Curvessor/blob/master/LICENSE) | master | [link](https://www.unevens.net/curvessor.html) |
| Valentine | tote-bag-labs | Yes | Yes | Direct | VST3, LV2, CLAP | [GPL-3.0](https://github.com/tote-bag-labs/valentine/blob/main/LICENSE) | 1.0.1 | [link](https://github.com/tote-bag-labs/valentine) |
| ZeroComp | Jun-Murakami | Yes | Yes | Direct | VST3, LV2, CLAP | [AGPL-3.0](https://github.com/Jun-Murakami/ZeroComp/blob/main/LICENSE) | 1.1.7 | [link](https://github.com/Jun-Murakami/ZeroComp) |
| ZeroEQ | Jun-Murakami | Yes | Yes | Direct | CLAP, LV2, VST3 | [AGPL-3.0](https://github.com/Jun-Murakami/ZeroEQ/blob/main/LICENSE) | 1.0.7 | [link](https://github.com/Jun-Murakami/ZeroEQ) |

### Time & Spatial

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Dragonfly Reverb | Michael Willis | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/michaelwillis/dragonfly-reverb/blob/master/LICENSE) | 3.2.10 | [link](https://github.com/michaelwillis/dragonfly-reverb) |
| KlangFalter | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| MVerb | DISTRHO | Yes | Yes | Direct | LV2 | — | 1.1 | [link](https://distrho.sourceforge.io/) |
| Pitched Delay | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| CHOW Phaser | Chowdhury DSP | Yes | Yes | Direct | VST3, LV2 | [BSD](https://github.com/jatinchowdhury18/ChowPhaser/blob/master/LICENSE) | 1.1.1 | [link](https://github.com/jatinchowdhury18/ChowPhaser) |
| Room Reverb | ElephantDSP | Yes | Yes | Direct | CLAP, LV2, VST3 | [GPL-3.0](https://github.com/cvde/RoomReverb/blob/main/LICENSE) | 1.4.1 | [link](https://github.com/cvde/RoomReverb) |
| DEL2 | magnetophon | Yes | Yes | Direct | VST3, CLAP | [AGPL-3.0](https://github.com/magnetophon/DEL2/blob/main/LICENSE) | 0.2.0 | [link](https://github.com/magnetophon/DEL2/) |
| Chow Matrix | Chowdhury DSP | Yes | Yes | Direct | CLAP, VST3, LV2 | [BSD-3-Clause](https://github.com/Chowdhury-DSP/ChowMatrix/blob/main/LICENSE) | 1.3.0 | [link](https://chowdsp.com/products.html#matrix) |
| QDelay | tiagolr | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/tiagolr/qdelay/blob/master/LICENSE) | 1.1.2 | [link](https://github.com/tiagolr/qdelay) |
| Sirial | tiagolr | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/tiagolr/sirial/blob/master/LICENSE) | 1.1.1 | [link](https://github.com/tiagolr/sirial) |
| TIME-12 | tiagolr | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/tiagolr/time12/blob/master/LICENSE) | 1.2.3 | [link](https://github.com/tiagolr/time12) |
| Panoramatone | PilCAki | No | Yes | Assisted | VST3 | — | 0.2.0 | [link](https://pilcaki.github.io/sunbunny/) |
| Tentacles | PilCAki | No | Yes | Assisted | VST3 | — | — | [link](https://pilcaki.github.io/sunbunny/plugins/tentacles/) |
| Aelapse | smiarx | Yes | Yes | Direct | VST3, LV2 | [GPL-3.0](https://github.com/smiarx/aelapse/blob/develop/LICENSE) | 1.0.1 | [link](https://github.com/smiarx/aelapse/) |
| TapeMachine | dusk audio | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/dusk-audio/dusk-audio-plugins/blob/main/LICENSE) | 1.0.9 | [link](https://dusk-audio.github.io/) |
| DuskVerb | dusk audio | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/dusk-audio/dusk-audio-plugins/blob/main/LICENSE) | 0.5.3 | [link](https://dusk-audio.github.io/) |
| WetDelay | yonie | Yes | Yes | Direct | VST3 | [MIT](https://github.com/yonie/WetDelay/blob/main/LICENSE) | 1.1.4 | [link](https://github.com/yonie/WetDelay/) |
| WetReverb | yonie | Yes | Yes | Direct | VST3 | [MIT](https://github.com/yonie/WetReverb/blob/main/LICENSE) | 1.0.1 | [link](https://github.com/yonie/WetReverb/) |
| TAL-G-Verb | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| TAL-Dub-X | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| DLAY Lite | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/dlay-lite) |
| DLAY | FRCTL Audio | No | No | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/dlay) |
| Vintage Delay | PAA Audio | No | No | Assisted | VST3 | — | — | [link](https://paa-audio.de/plugins/vintage-delay) |
| Aether | Dougal-s | Yes | Yes | Direct | LV2 | [MIT](https://github.com/Dougal-s/Aether/blob/master/LICENSE.md) | 1.2.1 | [link](https://github.com/Dougal-s/Aether) |
| CloudReverb | xunil-cloud | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/xunil-cloud/CloudReverb/blob/master/LICENSE) | 0.5 | [link](https://github.com/xunil-cloud/CloudReverb) |
| REEV-R | tiagolr | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/tiagolr/reevr/blob/master/LICENSE) | 1.4.0 | [link](https://github.com/tiagolr/reevr) |
| Delay | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/delay/) |
| Mverb 2020 | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/figbug/mverb/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/mverb2020/) |
| Sample Delay | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/sampledelay/) |
| Simple Verb | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/simpleverb/) |
| Protoverb | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/protoverb/) |
| Turbo Paco | ArtV audio | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/RafaGago/artv-audio/blob/HEAD/LICENSE) | mix-maxtrix-v1.10.2 | [link](https://www.kvraudio.com/product/turbo-paco-by-artv) |
| VitaliumVerb | Billy Messenger | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/BillyDM/vitalium-verb/blob/HEAD/LICENSE) | 1.3.0 | [link](https://github.com/BillyDM/vitalium-verb) |
| Doobie | DatanoiseTV | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/DatanoiseTV/doobie/blob/HEAD/LICENSE) | 0.25.0 | [link](https://github.com/DatanoiseTV/doobie) |
| VitalReverb | ManasWolrd | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/ManasWolrd/dev-plugins/blob/HEAD/LICENSE) | STTR@0.1.0 | [link](https://manaswolrd.github.io/en/index.html#vitalreverb) |
| Crimson | Michael Angulo | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/MichaelAngulo3232/crimson-chorus/blob/HEAD/LICENSE) | 1.1.1 | [link](https://pyfessional.tech/) |
| microbiome | dsmaugy | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/dsmaugy/microbiome/blob/HEAD/LICENSE) | 1.0.0 | [link](https://github.com/dsmaugy/microbiome) |
| Pulp Fiction | vivekvjyn | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/vivekvjyn/Pulp-Fiction/blob/HEAD/LICENSE) | tremolo | [link](https://github.com/vivekvjyn/Pulp-Fiction) |
| RS Algorithmic Verb | reillypascal | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/reillypascal/RSAlgorithmicVerb/blob/HEAD/LICENSE) | 0.5.5 | [link](https://github.com/reillypascal/RSAlgorithmicVerb) |
| Mango | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/Mango/blob/HEAD/LICENSE) | 0.2.0 | [link](https://fx-mechanics.com/plugins.html) |
| AmbiRR2 | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/AmbiRR2/blob/HEAD/LICENSE) | 0.1.2 | [link](https://fx-mechanics.com/plugins.html) |
| ACM530X1 Stereo Reverb | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm530x1/index.html) |
| EchoVibe | Audio Assault | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://audioassault.mx/) |
| EchoVerb | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/EchoVerb) |
| Moon Echo | AudioThing | No | Yes | Assisted | CLAP, VST3, VST2 | — | — | [link](https://www.audiothing.net/effects/moon-echo/) |
| Parrot | Darkpalace Studio | No | Yes | Assisted | CLAP, VST3, LV2 | — | — | [link](https://darkpalace.studio/products/parrot) |
| Endless | DDMF | No | Yes | Assisted | VST3 | — | — | [link](https://ddmf.eu/freeware/) |
| Sala | Fors | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://fors.fm/sala) |
| SWRL Lite | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/swrl-lite) |
| SWRL | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/swrl) |
| Aura Lite | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/aura-lite) |
| Aura | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/aura-lite) |
| GChorus | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gchorus.htm) |
| GDelay | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gdelay.htm) |
| GDuckDly | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gduckdly.htm) |
| GRevDly | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/grevdly.htm) |
| DualDelay | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-DualDelay) |
| RoomEncoder | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-RoomEncoder) |
| Delirion | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/delirion) |
| FogPad | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/fogpad) |
| Rechoir | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/rechoir) |
| Regrader | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/regrader) |
| Uranus Delay | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/uranus_delay/) |
| DarkR FREE | Maniac Audio | No | Yes | Assisted | VST3 | — | — | [link](https://maniacaudiovst.com/product/darkr-reverb-free/) |
| Flying Chorus Stereo | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/electric-chorus-freeware/) |
| Flying delay | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/flying-delay-freeware/) |
| Stereo Flying Tremolo | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/stereo-tremolo-freeware/) |
| Flying Phaser stereo | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/flyingphaser-freeware/) |
| Flying Reverb | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/flying-reverb/) |
| TAL-Reverb-4 | TAL Software | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://tal-software.com/products/tal-reverb-4) |
| Twangström | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/twangstrom/) |
| Colour Copy | u-he | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://u-he.com/products/colourcopy/) |
| MFM2 | u-he | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://u-he.com/products/mfm2/) |
| Stripes | Warmth | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://warmth.dev/products/stripes) |
| Richter | White Elephant Audio | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/jd-13/Richter-Tremolo/blob/HEAD/LICENSE) | — | [link](https://whiteelephantaudio.com/plugins/richter) |
| MF Reverb | Ygg Audio | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://audio.yggdrasilrecords.net/) |
| S1 Chorus / Flanger | Ygg Audio | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://audio.yggdrasilrecords.net/) |
| Spaceship Delay | Musical Entropy | No | Yes | Assisted | VST3 | — | — | [link](https://www.musicalentropy.com/SpaceshipDelay.html) |
| Voyage Voyage | Musical Entropy | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://www.musicalentropy.com/VoyageVoyage.html) |

### Creative & Utility

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Noise Repellent | lucianodato | Yes | Yes | Direct | LV2 | [LGPL-3.0](https://github.com/lucianodato/noise-repellent/blob/master/LICENSE) | 0.2.5 | [link](https://github.com/lucianodato/noise-repellent/) |
| EasySSP | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| Stereo Source Separator | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| DPF Plugins | DISTRHO | Yes | Yes | Direct | CLAP, VST3, LV2 | [Various](https://github.com/DISTRHO/DPF-Plugins/blob/main/LICENSE) | 1.7 | [link](https://distrho.sourceforge.io/) |
| Arctican Plugins | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| dRowAudio Plugins | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| Juced Plugins | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| NDC Plugins | DISTRHO | Yes | Yes | Direct | LV2 | — | 1.1 | [link](https://distrho.sourceforge.io/) |
| TAL Plugins | DISTRHO Ports | Yes | Yes | Direct | LV2 | — | 2018-04-16 | [link](https://distrho.sourceforge.io/) |
| CHOW Tape Model | Chowdhury DSP | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/jatinchowdhury18/AnalogTapeModel/blob/master/LICENSE) | 2.11.4 | [link](https://github.com/jatinchowdhury18/AnalogTapeModel) |
| ChowMultiTool | Chowdhury DSP | Yes | Yes | Direct | CLAP, LV2, VST3 | [GPL-3.0](https://github.com/Chowdhury-DSP/ChowMultiTool/blob/main/LICENSE) | 1.1.0 | [link](https://github.com/Chowdhury-DSP/ChowMultiTool) |
| MPE Emulator | Attila M. Magyar | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/attilammagyar/mpe-emulator/blob/main/LICENSE.txt) | 1.2.3 | [link](https://github.com/attilammagyar/mpe-emulator) |
| ZL Splitter | ZL Audio | Yes | Yes | Direct | VST3, LV2 | — | 0.3.0 | [link](https://github.com/ZL-Audio/ZLSplitter) |
| TAL-DAC | TAL Software | No | No | Assisted | CLAP, VST3, VST2 | — | — | [link](https://tal-software.com/) |
| INTERSECT | tucktuckg00se | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/tucktuckg00se/INTERSECT/blob/main/LICENSE) | 0.10.8 | [link](https://github.com/tucktuckg00se/INTERSECT/) |
| Spectrus | Morphulus | No | Yes | Assisted | VST3, LV2 | — | 1.1.1 | [link](https://morphulus.com/) |
| WarpCore | Manas World | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/ManasWolrd/WarpCore/blob/main/LICENSE) | 0.0.11 | [link](https://github.com/ManasWolrd/WarpCore/) |
| Chord Analyzer | dusk audio | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/dusk-audio/dusk-audio-plugins/blob/main/LICENSE) | 1.1.1 | [link](https://dusk-audio.github.io/) |
| Zam Plugin Suite | ZamAudio | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/zamaudio/zam-plugins/blob/master/COPYING) | 4.5 | [link](https://www.zamaudio.com/?p=976) |
| agnarohm v2 | iraisynn attinom | No | No | Assisted | CLAP, LV2, VST3 | — | — | [link](https://iraisynn-attinom.itch.io/agnarohm-v2) |
| Tape56K | PAA Audio | No | No | Assisted | VST3 | — | — | [link](https://paa-audio.de/plugins/tape56k) |
| APU Dynamics Optimizer | APU Software | No | No | Assisted | — | — | 5.6.2 | [link](Optimizer) |
| ConsoleX | airwindows | Yes | Yes | Direct | CLAP, VST3 | [MIT](https://github.com/airwindows/ConsoleXPre/blob/main/LICENSE) | 0.0.7 | [link](https://airwindows.com/) |
| GATE-12 | tiagolr | Yes | Yes | Direct | LV2, VST3 | [GPL-3.0](https://github.com/tiagolr/gate12/blob/master/LICENSE) | 1.3.3 | [link](https://github.com/tiagolr/gate12) |
| master_me | trummerschlunk | Yes | Yes | Direct | CLAP, VST2, VST3, LV2, LADSPA | [GPL-3.0](https://github.com/trummerschlunk/master_me/blob/master/LICENSE) | 1.3.1 | [link](https://github.com/trummerschlunk/master_me) |
| Panacea | consint | Yes | Yes | Direct | VST2 | [GPL-3.0](https://github.com/consint/Panacea/blob/main/LICENSE) | 1.0.1 | [link](https://www.consint.net/posts/panacea/) |
| PodcastPlugins | trummerschlunk | Yes | Yes | Direct | CLAP, VST2, VST3, LV2, LADSPA | [GPL-3.0](https://github.com/trummerschlunk/PodcastPlugins/blob/main/LICENSE) | 1.0.0 | [link](https://github.com/trummerschlunk/PodcastPlugins) |
| reTuner | Kushview | Yes | Yes | Direct | CLAP, VST3, LV2 | [GPL-3.0](https://github.com/kushview/retuner/blob/main/LICENSE) | 1.1.0 | [link](https://kushview.net/product/retuner-download/) |
| Spectral Shift | trencrumb | Yes | Yes | Direct | CLAP, LV2, VST3 | [MIT](https://github.com/trencrumb/SpectralShift/blob/main/LICENSE) | 0.1.1 | [link](https://github.com/trencrumb/SpectralShift) |
| K-Meter | mzuther | Yes | Yes | Direct | VST2 | [GPL-3.0](https://github.com/mzuther/K-Meter/blob/master/LICENSE) | 2.8.2 | [link](https://github.com/mzuther/K-Meter) |
| StompTuner | brummer10 | Yes | Yes | Direct | CLAP, LV2, VST3 | [GPL-3.0-or-later](https://github.com/brummer10/StompTuner/blob/master/LICENSE) | 0.5 | [link](https://github.com/brummer10/StompTuner) |
| solidArp | SolidFuel | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/SolidFuel/Arp/blob/master/LICENSE) | 0.3.0 | [link](https://github.com/SolidFuel/Arp) |
| Resonarium Effect | Gabriel Soule | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/gabrielsoule/resonarium/blob/main/LICENSE) | 0.0.11 | [link](https://ccrma.stanford.edu/~gns/) |
| solidUtility | SolidFuel | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/SolidFuel/Utility/blob/main/LICENSE) | 1.0.0 | [link](https://github.com/SolidFuel/Utility) |
| Expander | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/expander/) |
| Stereo Enhancer | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/stereoenhancer/) |
| Stereo Processor | SocaLabs | Yes | Yes | Direct | VST3, LV2, VST2 | [BSD-3-Clause](https://github.com/FigBug/slPlugins/blob/HEAD/LICENSE) | — | [link](https://socalabs.com/effects/stereoprocessor/) |
| Ildaeil | Filipe Coelho (falkTX) | Yes | Yes | Direct | VST3, CLAP, LV2, VST2 | [GPL-2.0](https://github.com/DISTRHO/Ildaeil/blob/HEAD/LICENSE) | 1.3 | [link](https://github.com/DISTRHO/Ildaeil) |
| Wolf Shaper | Wolf Plugins | Yes | Yes | Direct | VST3, CLAP, LV2, VST2 | [GPL-3.0](https://github.com/wolf-plugins/wolf-shaper/blob/HEAD/LICENSE) | 1.0.2 | [link](https://wolf-plugins.github.io/wolf-shaper/) |
| ShowMIDI | Geert Bevin | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/gbevin/ShowMIDI/blob/HEAD/LICENSE) | 1.0.1 | [link](https://github.com/gbevin/ShowMIDI) |
| Maim | Arden Butterfield | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/ArdenButterfield/Maim/blob/HEAD/LICENSE) | 1.1.1 | [link](https://wildergardenaudio.com/maim/) |
| Hammer & Meißel | Florian Mrugalla | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/Mrugalla/Hammer-and-Meiszel/blob/HEAD/LICENSE) | st | [link](https://github.com/Mrugalla/Hammer-and-Meiszel) |
| Disflux | Dimethoxy Audio | Yes | Yes | Direct | VST3 | [AGPL-3.0](https://github.com/Dimethoxy/Disflux/blob/HEAD/LICENSE) | 1.2.0 | [link](https://dimethoxy.com/disflux) |
| NeuralNote | Damien Ronssin | Yes | Yes | Direct | VST3 | [Apache-2.0](https://github.com/DamRsn/NeuralNote/blob/HEAD/LICENSE) | 1.1.0 | [link](https://github.com/DamRsn/NeuralNote) |
| SpectMorph | Stefan Westerfeld | Yes | Yes | Direct | CLAP, LV2, VST2 | [LGPL-2.1](https://github.com/swesterfeld/spectmorph/blob/HEAD/LICENSE) | 1.0.0-beta3 | [link](https://www.spectmorph.org) |
| Mucap | Polygon | Yes | Yes | Direct | CLAP, VST3 | [GPL-3.0](https://github.com/polygon/mucap/blob/HEAD/LICENSE) | 0.9.0 | [link](https://github.com/polygon/mucap) |
| QPitch | Skynse | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/skynse/qpitch/blob/HEAD/LICENSE) | 1.3.1 | [link](https://github.com/skynse/qpitch) |
| GlaDos | Under The Mask | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/JosueFabian18/glados-granular-engine/blob/HEAD/LICENSE) | 1.0 | [link](https://sites.google.com/view/hisokaofficialmusic/inicio/glados-plugin) |
| STTR | ManasWolrd | Yes | Yes | Direct | VST3, LV2, VST2 | [GPL-3.0](https://github.com/ManasWolrd/dev-plugins/blob/HEAD/LICENSE) | STTR@0.1.0 | [link](https://github.com/ManasWolrd/dev-plugins/blob/main/docs/sttr.md) |
| Uhhyou Plugins (JUCE) | ryukau | Yes | Yes | Direct | VST3 | [AGPL-3.0](https://github.com/ryukau/UhhyouPluginsJuce/blob/HEAD/LICENSE) | UhhyouPluginsJuce0.2.0 | [link](https://ryukau.github.io/UhhyouPluginsJuce/en/) |
| SidStation ASID | Dehli Musikk | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/benjamindehli/sidstation-asid/blob/HEAD/LICENSE) | 1.2.0 | [link](https://www.dehlimusikk.no/en/products/sidstation-asid/) |
| TeAr | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/TeAr/blob/HEAD/LICENSE) | 0.4.2 | [link](https://fx-mechanics.com/plugins.html) |
| MoTo | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/MoTo/blob/HEAD/LICENSE) | 0.1 | [link](https://fx-mechanics.com/plugins.html) |
| Bloom | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/Bloom/blob/HEAD/LICENSE) | 0.1.0 | [link](https://fx-mechanics.com/plugins.html) |
| Flappy Chord | FX-Mechanics | Yes | Yes | Direct | VST3 | [LGPL-3.0](https://github.com/odoare/FlappyChord/blob/HEAD/LICENSE) | 0.1.0 | [link](https://fx-mechanics.com/plugins.html) |
| Plugdata | Plugdata Team | Yes | Yes | Direct | CLAP, VST3 | [GPL-2.0](https://github.com/plugdata-team/plugdata/blob/HEAD/LICENSE) | 0.9.3-2 | [link](https://plugdata.org/) |
| Calf Studio Gear | Calf Studio Gear | Yes | Yes | Direct | — | GPL-2.0 | — | [link](https://calf-studio-gear.org/) |
| BlueLab | BlueLab | No | Yes | Assisted | — | — | — | [link](https://bluelab-plugins.com/) |
| UnplugRed | UnplugRed | No | Yes | Assisted | — | — | — | [link](https://vst.unplug.red/) |
| The Usual Suspects | The Usual Suspects | No | Yes | Assisted | — | — | — | [link](https://dsp56300.wordpress.com/osirus/) |
| Stacker | Ablaze | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://www.ablazeaudio.com/freebies) |
| Lifter | Ablaze | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://www.ablazeaudio.com/freebies) |
| Pitcher | Ablaze | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://www.ablazeaudio.com/freebies) |
| ACM-3SA Passive Filter | ACMT | No | Yes | Assisted | VST3, VST2, CLAP | — | — | [link](https://www.acmt.co.uk/products/download-acm-3sa/index.html) |
| Speedrum Lite | Apisonic Audio | No | Yes | Assisted | VST2, VST3 | — | — | [link](https://www.apisonic-audio.com/freeware.html#speedrum-lite) |
| Transperc | Apisonic Audio | No | Yes | Assisted | VST2, VST3 | — | — | [link](https://www.apisonic-audio.com/freeware.html#transperc) |
| APU Loudness Contour | APU Software | No | Yes | Assisted | VST3 | — | — | [link](https://apu.software/contour/) |
| APU TrueGain | APU Software | No | Yes | Assisted | VST3 | — | — | [link](https://apu.software/truegain/) |
| Formant Shaping | ASAP | No | Yes | Assisted | VST3 | — | — | [link](https://forum.ircam.fr/shop/en/asap/formant-shaping) |
| Spectral Clipping | ASAP | No | Yes | Assisted | VST3 | — | — | [link](https://forum.ircam.fr/shop/en/asap/spectral-clipping) |
| Spectral Remix | ASAP | No | Yes | Assisted | VST3 | — | — | [link](https://forum.ircam.fr/shop/en/asap/spectral-remix) |
| atkDucker | atkAudio | No | Yes | Assisted | VST3 | — | — | [link](https://www.atkaudio.com/products/atkducker) |
| DoubleTake | Audio Assault | No | Yes | Assisted | VST3, LV2 | — | — | [link](https://audioassault.mx/plugin/DoubleTake) |
| BreadSlicer | Audio Blast | No | Yes | Assisted | VST2, VST3 | — | — | [link](https://www.audioblast.me/breadslicer/) |
| Filterjam | AudioThing | No | Yes | Assisted | CLAP, VST3, VST2 | — | — | [link](https://www.audiothing.net/effects/filterjam/) |
| Big Mon | Big Man Labs | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://www.bigman-labs.com/products/big-mon/) |
| Melody Harmonizer | Bitsonic | No | Yes | Assisted | VST3 | — | — | [link](https://vstplug-ins.com/melody-harmonizer.php) |
| plasticityFilter | Bom Shanka Machines | No | Yes | Assisted | VST2 | — | — | [link](https://bomshankamachin.es/plugins/plasticityFilter) |
| YouAreNotCrazy | Bruce James | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://www.brucejames.studio/downloads/youarenotcrazy) |
| ANINA | CRQL | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://crql.works/anina/) |
| Transport | DDMF | No | Yes | Assisted | VST3 | — | — | [link](https://ddmf.eu/freeware/) |
| GRN Lite | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/grn-lite) |
| GRN | FRCTL Audio | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://frctlaudio.com/products/grn) |
| TripleDist | FX-Mechanics | Yes | Yes | Direct | VST2, VST3 | [LGPL-3.0](https://github.com/odoare/TripleDist/blob/HEAD/LICENSE) | — | [link](https://fx-mechanics.com/plugins.html) |
| PiWheeG | FX-Mechanics | Yes | Yes | Direct | VST2, VST3 | [LGPL-3.0](https://github.com/odoare/PiWheeG/blob/HEAD/LICENSE) | — | [link](https://fx-mechanics.com/plugins.html) |
| GBand | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gband.htm) |
| GClip | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gclip.htm) |
| GFader | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gfader.htm) |
| GGain | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/ggain.htm) |
| GGrain | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/ggrain.htm) |
| GHi | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/ghi.htm) |
| GLow | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/glow.htm) |
| GLFO | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/glfo.htm) |
| GNormal | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gnormal.htm) |
| GSnap | GVST | No | Yes | Assisted | VST2 | — | — | [link](https://www.gvst.co.uk/gsnap.htm) |
| StereoEncoder | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-StereoEncoder) |
| AllRADecoder | IEM | Yes | Yes | Direct | VST2, VST3, LV2 | GPL-3.0 | — | [link](https://plugins.iem.at/#tab-AllRADecoder) |
| Phlegetron | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/phlegetron) |
| Transformant | igorski | No | Yes | Assisted | VST3 | — | — | [link](https://www.igorski.nl/plugins/transformant) |
| PCM2612 Retro Decimator Unit | Inphonik | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://www.inphonik.com/products/pcm2612-retro-decimator-unit) |
| Dense Fog Machine | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/dense_fog_machine/) |
| Mars Distortion | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/mars_distortion/) |
| Mercury Filter | JoaCHIP | No | Yes | Assisted | VST3 | — | — | [link](https://www.robotplanet.dk/audio_plugins/mercury_filter/) |
| KClip Zero | Kazrog | No | Yes | Assisted | LV2, VST2, VST3 | — | — | [link](https://kazrog.com/collections/audio-plugins/products/kclip-zero) |
| AB Reference | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/ab-reference/) |
| Mix Space | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/mix-space/) |
| Smear Campaign | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/smear-campaign/) |
| Detail Preserving Clipper | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/detail-preserving-clipper/) |
| Mannix Phat | MANNIX² | No | Yes | Assisted | VST3 | — | — | [link](https://mannixsquared.com/plugins/mannix-phat/) |
| Iron Deck | M Media Audio | No | Yes | Assisted | VST3 | — | — | [link](https://www.mmediaaudio.com/plugins/iron-deck/) |
| Harsmallow | MousePlugins | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://mouseplugins.com/en/products/harshmallow) |
| Polarity-SC-Dark | Polarity | Yes | Yes | Direct | VST3, CLAP | [GPL-3.0](https://github.com/polarity/plugin.nih.polarity-sc-dark/blob/HEAD/LICENSE) | — | [link](https://polarity.productions/polarity-sc/) |
| Polarity-RES | Polarity | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://polarity.productions/polarity-res/) |
| Polarity-Recorder | Polarity | No | Yes | Assisted | VST3 | — | — | [link](https://polarity.productions/polarity-recorder/) |
| Skew | Sinevibes | No | Yes | Assisted | VST3 | — | — | [link](https://www.sinevibes.com/skew/) |
| Tarabia Mk1 | Smao Lab | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://smaolab.org/product/tarabia-mk1-free-version/) |
| Taratube | Smao Lab | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://smaolab.org/product/taratube-free-version/) |
| Taralead | Smao Lab | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://smaolab.org/product/taralead-free-version/) |
| Akira-Filter | Smao Lab | No | Yes | Assisted | CLAP, LV2, VST3 | — | — | [link](https://smaolab.org/akira-filter/) |
| VocLyrics | Studio9 Plugins | No | Yes | Assisted | VST3 | — | — | [link](https://recordingstudio9.com/voclyrics/) |
| Lost-Tapes | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/lost-tapes-freeware/) |
| Lost-Vinyl | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/lost-vinyls-freeware/) |
| Lost-Sampler | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/lost-sampler-freeware/) |
| Stereo automatic Flying Wahwah | SuperflyDSP | No | Yes | Assisted | VST3 | — | — | [link](https://superflydsp.com/index.php/automatic-wahwah-freeware/) |
| TAL-Filter-2 | TAL Software | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tal-software.com/products/tal-filter) |
| TAL-Vocoder | TAL Software | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tal-software.com/products/tal-vocoder) |
| TL NoiseReducer | ToneLib | No | Yes | Assisted | VST3, VST2 | — | — | [link](https://tonelib.net/tl-noisereducer.html) |
| Uhbik 2.0 | u-he | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://u-he.com/products/uhbik/) |
| Bit Crusher | Warmth | No | Yes | Assisted | CLAP, VST3 | — | — | [link](https://warmth.dev/products/bit-crusher) |
| MONSTR | White Elephant Audio | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/jd-13/MONSTR-Stereo-Imaging/blob/HEAD/LICENSE) | — | [link](https://whiteelephantaudio.com/plugins/monstr) |
| Carve | White Elephant Audio | Yes | Yes | Direct | VST3 | [GPL-3.0](https://github.com/jd-13/Carve-Distortion/blob/HEAD/LICENSE) | — | [link](https://whiteelephantaudio.com/plugins/carve) |
| Auto Tune | x42 | Yes | Yes | Direct | LV2 | [GPL-2.0](https://github.com/x42/fat1.lv2/blob/HEAD/LICENSE) | — | [link](https://x42-plugins.com/x42/x42-autotune) |
| Whirl Speaker | x42 | No | Yes | Assisted | LV2 | — | — | [link](https://x42-plugins.com/x42/x42-whirl) |
| GrooveTransfer | Xeni Audio | No | Yes | Assisted | VST3, CLAP | — | — | [link](https://xeni-audio.com/groovetransfer.html) |
| tonespace | mucoder | No | Yes | Assisted | VST2 | — | — | [link](https://www.mucoder.net/en/tonespace/) |
| Glitch2 | Illformed | No | Yes | Assisted | VST2, VST3 | — | — | [link](https://illformed.com/glitch/) |

## Utilities

### Creative & Desktop

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| Ossia Score | ossia | Yes | Yes | Direct | — | — | 3.8.2 | [link](https://ossia.io/) |
| BambooTracker | BambooTracker | Yes | Yes | Direct | — | — | 0.6.5 | [link](https://bambootracker.github.io/BambooTracker/) |
| MilkyTracker | MilkyTracker | Yes | Yes | Direct | — | — | 1.05.01 | [link](https://milkytracker.org/) |
| MuseScore Studio | MuseScore | Yes | Yes | Direct | — | [GPL-2.0](https://github.com/musescore/MuseScore/blob/main/LICENSE.txt) | 4.6.5 | [link](https://cdn.jsdelivr.net/musescore/) |
| EasyLink | PAA Audio | No | Yes | Assisted | VST3 | — | — | [link](https://paa-audio.de/plugins/easylink) |
| Unshuffle | calloga | Yes | Yes | Direct | — | [MIT](https://github.com/calloga/unshuffle/blob/main/LICENSE) | 1.0.2 | [link](https://calloga.com/) |
| Stemkit | danielravina | Yes | Yes | Direct | — | [MIT](https://github.com/danielravina/stemkit/blob/main/LICENSE) | 0.1.23 | [link](https://stemkit.pages.dev/) |

### System Tuning

| Name | Vendor | Open Source | Free Version | Install Mode | Formats | License | Version | Site |
|------|--------|-------------|--------------|--------------|---------|---------|---------|------|
| RTCQS | rtcqs | Yes | Yes | Direct | — | [MIT](https://spdx.github.io/spdx-spec/v3.0.1/annexes/spdx-license-expressions/) | — | [link](https://pypi.org/project/rtcqs/) |

---
_Total: 569 packages._
