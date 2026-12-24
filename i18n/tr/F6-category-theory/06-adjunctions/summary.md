---
title: Özet
source: content/F6-category-theory/06-adjunctions/summary.md
source_hash: "9122e3a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $S$ üzerindeki serbest grup, $F(S) \to G$ homomorfizmaları ile $S \to U(G)$ fonksiyonları arasında, $S$'de ve $G$'de doğal olan bir birebir örten fonksiyonla belirlenir (@prop:adj-free-group). Serbest Abel grupları, serbest modüller ve polinom halkaları da aynı biçimdedir (@ex:adj-free-three).
- Bir $F \dashv G$ eşlenikliği, $X$'te ve $Y$'de doğal olan bir $\mathcal{D}(F(X), Y) \cong \mathcal{C}(X, G(Y))$ birebir örten fonksiyonudur (@def:adj-adjunction). $F$ sol eşlenik, $G$ sağ eşleniktir.
- $\eta \colon 1 \Rightarrow G F$ eşlenikliğin birimi ve $\varepsilon \colon F G \Rightarrow 1$ eşlenikliğin kobirimi üçgen özdeşliklerini sağlar ve böyle bir çift eşlenikliği belirler (@thm:adj-unit-counit). Bir sol eşlenik ancak ve ancak her nesnenin $G$'ye giden bir evrensel oku varsa vardır (@thm:adj-universal-arrows).
- Değişmelileştirme, grup halkası, ayrık ve aşikâr uzaylar, koçarpım ve çarpım, üstel nesne ve alt kümelerin doğrudan ve ters görüntüleri eşlenik funktörlerdir (@prop:adj-abelianization, @prop:adj-discrete-indiscrete, @prop:adj-exponential).
- Yansıtıcı bir alt kategori, içerme funktörünün bir sol eşleniği olan tam alt kategoridir (@def:adj-reflective). Bir sağ eşlenik ancak ve ancak kobirim bir izomorfizma ise tam sadıktır (@thm:adj-reflective). Abel grupları, burulmasız gruplar, Hausdorff uzayları ve kompakt Hausdorff uzayları yansıtıcıdır (@prop:adj-hausdorff, @prop:adj-stone-cech), ama cisimler değişmeli halkalar içinde yansıtıcı değildir.
- Eşlenikler tek bir doğal izomorfizma farkıyla tektir (@thm:adj-unique) ve eşlenikliklerin bileşkesi alınabilir (@prop:adj-compose). Sağ eşlenikler limitleri, sol eşlenikler kolimitleri korur (@thm:adj-preserves-limits). Bu yüzden $\mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün sağ eşleniği yoktur ve serbest grup funktörünün sol eşleniği yoktur.
- Bir Galois bağlantısı, kısmi sıralı kümeler arasındaki bir eşlenikliktir (@def:adj-galois). Onun $g \circ f$ kapanış operatörünün kapalı elemanları vardır ve bunlar öbür taraftaki kapalı elemanlara karşılık gelir (@prop:adj-galois-closure). Tam kafesler arasında monoton bir fonksiyonun alt eşleniği ancak ve ancak bütün en büyük alt sınırları koruyorsa vardır (@prop:adj-galois-meets). Taban fonksiyonu, alt kümelerin görüntüleri ve Kuratowski kapanışı örneklerdir.
- Her denklik bir eşlenik denkliğin parçasıdır (@thm:adj-adjoint-equivalence) ve her eşleniklik, birim ile kobirimin izomorfizma olduğu nesneler arasındaki bir denkliğe kısıtlanır (@prop:adj-fixed). Skalerlerin genişletilmesi, skalerlerin kısıtlanmasının sol eşleniğidir.
- `galois` paketi, sonlu kısmi sıralı kümeler arasındaki monoton bir fonksiyonun alt ve üst eşleniklerini (@alg:adj-galois) ve bir Galois bağlantısının kapalı elemanlarını hesaplar. Ayrıca sonlu kategoriler arasındaki bir eşlenikliğin üçgen özdeşliklerini kontrol eder (@alg:adj-triangles).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F \dashv G$ | $F$, $G$'nin sol eşleniğidir | @sec:adj-definition |
| $\eta$ | bir eşlenikliğin birimi, birim funktörden $G F$'ye giden doğal dönüşüm | @sec:adj-definition |
| $\varepsilon$ | bir eşlenikliğin kobirimi, $F G$'den birim funktöre giden doğal dönüşüm | @sec:adj-definition |
| $G^{\mathrm{ab}}$ | bir $G$ grubunun değişmelileştirmesi, komütatör alt grubuna göre bölüm grubu | @sec:adj-gallery |
| $\mathbb{Z}[G]$ | bir $G$ grubunun grup halkası | @sec:adj-gallery |
| $R^{\times}$ | bir $R$ halkasının tersinir elemanlar grubu | @sec:adj-gallery |
| $\Delta$ | bir kategoriden kendisiyle çarpımına giden köşegen funktör | @sec:adj-gallery |
| $Z^Y$ | $Y$'den $Z$'ye giden fonksiyonların kümesi | @sec:adj-gallery |
| $f_\ast$ | bir $f$ fonksiyonu altında alt kümelerin doğrudan görüntüsü | @sec:adj-gallery |
| $f^\ast$ | bir $f$ fonksiyonu altında alt kümelerin ters görüntüsü | @sec:adj-gallery |
| $\forall_f$ | ters görüntünün sağ eşleniği, bütün lifi bir alt kümede kalan noktaların kümesi | @sec:adj-gallery |
| $\beta X$ | bir $X$ uzayının Stone-Čech kompaktlaştırması | @sec:adj-reflective |
| $\lfloor r \rfloor$ | bir $r$ gerçek sayısının taban değeri, $r$'yi aşmayan en büyük tam sayı | @sec:adj-galois |
