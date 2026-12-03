<div align="center">

# moosytype
**ZMK Matrix Training with a familiar, buttery-smooth feel**

[![HTML5](https://img.shields.io/badge/HTML5-Strict-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-00FF66?style=for-the-badge)](#)
[![Monkeytype Math](https://img.shields.io/badge/Monkeytype_WPM-Strict-e2b714?style=for-the-badge)](#)
[![Moosy Research](https://img.shields.io/badge/Moosy_Research-2026-00E5FF?style=for-the-badge)](#)

*To love is to recognize. Master your split ergonomic keyboard with interactive visual aids.*

<br>

<a href="https://moosylog.github.io/moosytype/" target="_blank">
  <img 
    src="https://img.shields.io/badge/🚀%20LAUNCH%20MOOSYTYPE-CLICK%20TO%20START-e2b714?style=for-the-badge"
    alt="Launch Moosytype"
  />
</a>

<br><br>

</div>

---

## 🌐 Overview

Moosytype is a simple typing trainer built specifically for split, ergonomic, and columnar keyboards. 

Instead of making you guess where your keys are, it shows a live, interactive map of your exact keyboard on the screen. As you type, it highlights the keys you need to hit next. It also lets you test-drive new layouts like Colemak-DH or Dvorak to build up your muscle memory *before* you actually flash them to your hardware.

---

## ✨ Key Highlights

* **Visualize Your Split Keyboard:** Map your Glove80, Go60, Orca Echo, Corne, or Voyager in QWERTY, Colemak-DH, Dvorak, or any custom layout.
* **Test Drive Before Flashing:** Practice any QWERTY alternative safely in your browser *before* flashing it to your keyboard's firmware.
* **Monkeytype-Inspired Experience:** Train inside a clean, beautiful, and instantly familiar fluid interface.
* **Algorithmic Mistake Tracking:** Automatically generate targeted practice sessions to isolate and fix your weakest keys.
* **Open Source & Local:** Free, transparent, and private. Everything runs in your browser with zero backend or dependencies.


* **Multi-Language:** An input-language selector (English, Spanish, French, Italian, Portuguese, Hebrew, Arabic) teaches blind typing in each language, with words sourced from Monkeytype. Hebrew and Arabic switch the on-screen keyboard to their standard script layout (SI-1452 / Arabic 101) and render right-to-left; the Latin languages keep your chosen layout so you can drill it with foreign-language text.

---

## ⌨️ Supported Keyboards

* MoErgo Glove80  
* MoErgo Go60  
* Corne (42-key)  
* ZSA Voyager  
* Keychron Orca Echo (49-key)  
* Standard ANSI 60%  

### 🔗 Launch Links

Add `?kb=` to the URL to open a specific board (the choice is also written back to the URL, so it's shareable):

| Keyboard | Launch link | `kb` value |
|---|---|---|
| MoErgo Go60 | [?kb=go60](https://moosylog.github.io/moosytype/?kb=go60) | `go60` |
| MoErgo Glove80 | [?kb=glove80](https://moosylog.github.io/moosytype/?kb=glove80) | `glove80` |
| Corne (42-key) | [?kb=corne](https://moosylog.github.io/moosytype/?kb=corne) | `corne` |
| ZSA Voyager | [?kb=voyager](https://moosylog.github.io/moosytype/?kb=voyager) | `voyager` |
| Keychron Orca Echo | [?kb=orca](https://moosylog.github.io/moosytype/?kb=orca) | `orca` (or `orcaecho`, `echo`) |
| Standard ANSI 60% | [?kb=ansi60](https://moosylog.github.io/moosytype/?kb=ansi60) | `ansi60` |

---

### 📁 Custom ZMK / MoErgo JSON Setup

Upload your layout's `.json` file directly into the settings menu. Moosytype's built-in LayerForge AST Engine will:
- Deep-parse ZMK behaviors (like `&mt`, `&lt`, and nested macros)  
- Strip modifiers to find the base character  
- Instantly map your actual OS output to your visual target layout  
- Allow you to drag-and-drop keys manually to tweak your matrix on the fly  

No manual coding or manual mapping required.

---

## 🕹️ How to Practice

1. Select your **Hardware**, **Source OS Layout**, and **Target Layout** in the settings (⚙️)  
2. Choose your mode: Words (Top 200), News (Live RSS), or Custom  
3. Start typing. The UI will instantly fade into a distraction-free Focus Mode  
4. Use the visual keyboard map if you forget where a key is located on your new layout  
5. Finish the test to see your exact Net WPM, Accuracy, and a Heatmap of missed keys  
6. Press `Enter` to instantly start a custom practice run targeting your specific mistakes  
7. Use `Tab + Enter` at any time to quick-restart the session  

---

## ⚠️ Training Modes

* **Words:** Practice raw muscle-memory with the standard English dictionary (10, 25, 50, or 100 words).  
* **News:** Type real, live sentences fetched from NPR and NYT to practice natural punctuation and capitalization.  
* **Custom:** Paste specific code snippets, books, or scripts to practice real-world typing scenarios.  
* **Mistakes:** An algorithmically generated mode that forces you to drill the specific characters you just failed in the previous run.
