---
title: "Özet"
source: content/G13-schemes/05-properties-of-morphisms/summary.md
source_hash: "fd1b76e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bu bölümün özellikleri hedef üzerinde yereldir, dolayısıyla onları test etmek için bir afin örtü yeter (@lem:mph-communication, @thm:mph-affine-local). Bileşke altında korunurlar ve kuazi sonlu dışında hepsinin taban değişimi altında korunduğu burada gösterilmiştir.
- Sonlu tipli, afin parçalar üzerinde sonlu sayıda üreteç ve kuazi kompakt demektir (@def:mph-finite-type). Bir Noether şeması üzerinde bu, sonlu sunumlu ile aynıdır.
- İnşa edilebilir bir kümenin, bir Noether şemasına giden sonlu tipli bir morfizma altındaki görüntüsü inşa edilebilirdir (@thm:mph-chevalley). Jenerik lif boş değilse görüntü boş olmayan bir açık küme içerir (@cor:mph-generic-image).
- Sonlu, bir modül olarak sonlu üreteçli demektir. Sonlu bir morfizma kapalıdır ve lifleri sonludur (@prop:mph-finite-closed). Sonlu, tam ile sonlu tiplinin birlikte olmasıdır.
- Bir cisim üzerinde ya da $\mathbb{Z}$ üzerinde sonlu tipli bir şemada bir nokta, ancak ve ancak kalan sınıfı cismi o cisim üzerinde sonlu ise ya da sonlu bir cisim ise kapalıdır. Kapalı noktalar her kapalı kümede yoğundur (@prop:mph-closed-points).
- Bir cisim üzerinde $\dim X$, fonksiyon cisminin aşkınlık derecesidir ve indirgenemez $X$ için $\dim Z + \operatorname{codim}(Z, X) = \dim X$'tir (@prop:mph-dimension).
- $x$'ten geçen lifin boyutu yalnızca kaynağın kapalı kümeleri üzerinde yukarı sıçrayabilir (@thm:mph-fibre-dimension).
- Örten, sonlu ve izomorfizma özellikleri jenerik liften tabanın bir açık kümesine yayılır (@prop:mph-spreading).
- Her tamlık şemasının bir normalleştirmesi vardır. Bir cisim üzerinde sonlu tipli şemalar için ve sayı cisimlerindeki düzenler için sonludur (@thm:mph-normalization).
- Bir Noether şemasına giden ayrılmış bir kuazi sonlu morfizma, bir açık daldırma ile onun ardından gelen sonlu bir morfizmanın bileşkesidir (@thm:mph-zariski, burada ispatlanmamıştır).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $f^{-1}(V) \to V$ | $f$'nin, hedefin bir $V$ açık kümesine kısıtlaması | @sec:mph-permanence |
| $N_d$ | sonlu bir cisim üzerinde derecesi $d$ olan kapalı noktaların sayısı | @sec:mph-closed-points |
| $\dim X$ | bir şemanın boyutu | @sec:mph-dimension |
| $\operatorname{codim}(Z, X)$ | indirgenemez kapalı bir alt kümenin koboyutu | @sec:mph-dimension |
| $\dim_x X$ | $x$'i içeren bir bileşenin en büyük boyutu | @sec:mph-dimension |
| $X_\eta$ | jenerik noktası $\eta$ olan bir tamlık şeması üzerindeki bir $X$ şemasının jenerik lifi | @sec:mph-spreading |
| $f_\eta$ | $f$'nin jenerik lifler üzerinde indüklediği morfizma | @sec:mph-spreading |
| $X_V$ | tabanın bir $V$ açık kümesinin $X$'teki ters görüntüsü | @sec:mph-spreading |
| $f_V$ | $f$'nin, tabanın bir $V$ açık kümesinin ters görüntülerine kısıtlaması | @sec:mph-spreading |
