---
title: Özet
source: content/F9-forcing/12-forcing-proof-assistant/summary.md
source_hash: "cf103a44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir ispat asistanı tipleri ve terimleri bilir. CH'nin bağımsızlığı için formülleri, türetimleri ve ZFC teorisini veri olarak tanımlamak ve tiplerden modeller kurmak gerekir.
- Bir küme, indis tipi olan bir ağaç olabilir ve iki ağaç küme olarak eşit olabilir (@def:fpax-pset). Bir evren, erişilemez bir kardinalin rolünü oynar.
- “Bağımsız”, $\varphi$ için bir türetim olmadığını ve $\neg \varphi$ için de bir türetim olmadığını söyler (@def:fpax-independence-statement).
- Boole değerli bir modelde her formülün $\mathbb{B}$ içinde bir değeri vardır (@def:fpax-boolean-valued-model). Eşitlik yasaları geçerlidir (@prop:fpax-bvm-equality) ve sonlu bir cebir hesaplanabilir (@alg:fpax-values). $p$ koşulu $\varphi$'yi ancak ve ancak $e(p)$ bu değerin altındaysa zorlar (@prop:fpax-forcing-values).
- Türetimler değerlerin alt sınırlarını korur (@thm:fpax-boolean-soundness) ve ZFC'nin her aksiyomunun değeri $1$'dir (@thm:fpax-bvm-zfc). Bu yüzden $1$'den farklı bir değer, ZFC tutarlıysa ZFC'nin bu cümleyi ispatlamadığını gösterir (@cor:fpax-independence).
- ccc özelliğini taşıyan bir cebir bütün kardinalleri $1$ değeriyle korur (@prop:fpax-cardinals). $2^{\omega_2 \times \omega}$ uzayının düzenli açık kümeler cebiri CH'ye $0$ değerini verir (@thm:fpax-cohen).
- Lean 3'teki ispat Boole değerlerini kullanır. Isabelle/ZF'deki ispat sayılabilir geçişken modelleri ve yerine koyma aksiyomunun 22 örneğini kullanır.
- 25 Aralık 2026'da şunların hiçbiri için bir makine ispatı bulamadık: $\mathbf{L}$ içinde GCH, Easton teoremi, Martin aksiyomunun bir modeli, Scott teoremi.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{U}$ | bir tipler evreni | @sec:fpax-sets |
| $(x_i)_{i : \alpha}$ | indis tipi $\alpha$ ve dalları $x_i$ olan ağaç | @sec:fpax-sets |
| $\Gamma \vdash \varphi$ | $\Gamma$'dan $\varphi$'nin bir türetimi vardır | @sec:fpax-syntax |
| $x \Rightarrow y$ | bir Boole cebirinin $\neg x \vee y$ elemanı | @sec:fpax-boolean |
| $\mathbf{V}^{\mathbb{B}}$ | bütün $\mathbb{B}$-adlarının sınıfı | @sec:fpax-boolean |
| $\lVert \varphi \rVert$ | $\varphi$'nin Boole değerli modeldeki değeri | @sec:fpax-boolean |
| $\sigma^e$ | bir $\mathbb{P}$-adı olan $\sigma$'nın $\mathbb{B}$-adı | @sec:fpax-boolean |
| $\check{x}$ | $x$ kümesinin $\mathbb{B}$-adı | @sec:fpax-bvm-zfc |
| $U_{\alpha, n}$ | $\alpha$ satırında ve $n$ sütununda $1$ bulunan tabloların kümesi | @sec:fpax-cohen |
