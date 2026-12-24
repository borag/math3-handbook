---
title: "Özet"
source: content/T5-local-fields/02-completions/summary.md
source_hash: "7dca480f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Arşimetçi olmayan bir mutlak değeri olan bir cismin bir tamlamasının değer grubu ve kalan sınıfı cismi aynıdır (@prop:lcmp-invariants). Bir tam cismin içine, mutlak değeri koruyan bir gömme tek bir biçimde genişler (@prop:lcmp-extension), dolayısıyla yoğun bir alt cismi olan bir tam cisim, o alt cismin tamlamasıdır (@cor:lcmp-recognize).
- Arşimetçi olmayan bir mutlak değeri olan bir tam cisimde bir seri ancak ve ancak terimleri 0'a giderse yakınsar. Terimlerin sırası önemli değildir (@prop:lcmp-series) ve her $\varepsilon > 0$ için yalnızca sonlu sayıda terim $\varepsilon$'dan büyükse çift katlı bir seri satır satır ya da sütun sütun toplanabilir (@lem:lcmp-double-series).
- Ayrık değerlemesi olan bir tam cismin her elemanı, $s_i$ basamakları bir temsilciler kümesinden gelen bir $\sum s_i\pi^i$ serisidir ve bu, tam olarak bir biçimde olur (@thm:lcmp-expansion). $\mathcal{O}_K$ halkası, $\mathcal{O}_K/\pi^n$ halkalarının ters limitidir (@prop:lcmp-limit).
- $k((t))$, $k(t)$'nin $t$'deki tamlamasıdır (@prop:lcmp-laurent-field). Bir seri, ancak ve ancak katsayıları bir konumdan sonra bir doğrusal indirgeme bağıntısını sağlıyorsa, sonlu $k$ için ise ancak ve ancak katsayıları bir konumdan sonra periyodikse bir rasyonel fonksiyondur (@prop:lcmp-rational).
- Aşikâr olmayan ve Arşimetçi olmayan bir mutlak değeri olan bir cisim, ancak ve ancak ayrık bir değerlemeyle tamsa ve kalan sınıfı cismi sonluysa yerel kompakttır (@thm:lcmp-locally-compact). Bunlar yerel cisimlerdir. Onlarda bir denklem sisteminin, her $\pi^n$ modülünde bir çözümü varsa tam sayılar halkasında bir çözümü vardır (@cor:lcmp-congruences).
- $K^\times \cong \mathbb{Z} \times U_K$'dir ve bir yerel cisim için $U_K$ kompakt ve açıktır (@prop:lcmp-units). Sonlu indeksli kapalı alt gruplar açıktır (@lem:lcmp-open-subgroups).
- Derecesi $n$ olan bir genişleme için $ef \leq n$'dir (@lem:lcmp-ef-bound). Bir global cismin Arşimetçi olmayan yerlerindeki tamlamaları yerel cisimlerdir (@prop:lcmp-global).
- $w \mapsto w(2 - uw)$ adımı, $u^{-1}$'in doğru basamaklarının sayısını ikiye katlar (@alg:lcmp-inverse).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat K$ | $K$ cisminin tamlaması | @sec:lcmp-completion |
| $K_v$ | $K$'nin $v$ yerindeki tamlaması | @sec:lcmp-completion |
| $\lvert K^\times \rvert$ | $K$'nin değer grubu, pozitif gerçek sayıların bir grubu | @sec:lcmp-completion |
| $\sum_{i \geq m} s_i\pi^i$ | basamakları bir temsilciler kümesinden gelen, yerel üretece göre açılım | @sec:lcmp-expansion |
| $k((t))$ | $k$ üzerindeki formal Laurent serileri cismi | @sec:lcmp-laurent |
| $\lvert x \rvert_K$ | $K$ yerel cisminin normalleştirilmiş mutlak değeri | @sec:lcmp-local-fields |
| $U_K$ | $K$'nin tam sayılar halkasının birimler grubu | @sec:lcmp-units |
| $U_K^{(n)}$ | bir yerel üretecin $n$-inci kuvveti modülünde 1 olan birimlerin grubu | @sec:lcmp-units |
