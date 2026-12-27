---
title: Özet
source: content/N20-geometric-measure-theory/08-currents/summary.md
source_hash: "429a3cf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kokütle, basit birim $m$-vektörler üzerindeki en büyük değerdir ve kütle normu onun dualidir (@def:curr-comass).
- Bir akım, formlar üzerinde sürekli bir doğrusal fonksiyoneldir ve $\partial T(\omega) = T(d\omega)$ eşitliği geçerlidir (@def:curr-current). Kütle alttan yarı süreklidir (@eq:curr-lsc). Kütlesi sonlu olan bir akım, bir $m$-vektör alanıyla birlikte bir ölçüdür (@prop:curr-finite-mass).
- $f$'den $g$'ye bir homotopi $g_\# T - f_\# T = \partial Q + R$ eşitliğini verir (@thm:curr-homotopy). Bir koni, sınırı olmayan bir akımı $\mathbf{M} \le \frac{R}{m+1} \mathbf{M}(T)$ olacak şekilde doldurur (@cor:curr-cone).
- Normal akımların Lipschitz görüntüleri vardır (@prop:curr-lipschitz-image). En yüksek boyutta bunlar sınırlı değişimli fonksiyonlardır (@thm:curr-top-dimension), sınır yoksa sabittirler (@cor:curr-constancy).
- Doğrultulabilir akımların katlılıkları tam sayıdır, integral akımların ise sınırı da doğrultulabilirdir (@def:curr-integral).
- Dilimlerin kütleleri $\int \mathbf{M}(\langle T, f, r \rangle) \, dr \le L \, \mathbf{M}(T)$ eşitsizliğini sağlar (@thm:curr-slicing). Bir integral akımın hemen her dilimi bir integral akımdır (@prop:curr-integral-slices).
- Düz norm bir dolguya ve bir artığa izin verir (@def:curr-flat-norm). Koboyut $1$ iken sınırı olmayan bir integral akım, iç içe kümelerin sınırlarının bir toplamıdır (@thm:curr-codim-one).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{D}^m(U)$, $\mathcal{D}_m(U)$ | $U$ içinde kompakt destekli $m$-formlar ve $U$ üzerindeki $m$-akımlar | @sec:curr-currents |
| $\lVert \varphi \rVert$, $\lVert \xi \rVert$ | bir $\varphi$ $m$-kovektörünün kokütlesi ve bir $\xi$ $m$-vektörünün kütle normu | @sec:curr-comass |
| $\partial T$ | bir $T$ akımının sınırı | @sec:curr-currents |
| $[\![M]\!]$ | yönlendirilmiş bir $M$ yüzeyi üzerinde integral alma akımı | @sec:curr-currents |
| $\mathbf{M}(T)$, $\lVert T \rVert$ | $T$'nin kütlesi ve kütle ölçüsü | @sec:curr-currents |
| $T \llcorner h$ | $T$'nin bir $h$ fonksiyonu ya da formu ile kısıtlaması | @sec:curr-currents |
| $f_\# T$ | $T$'nin bir $f$ dönüşümü altındaki görüntüsü | @sec:curr-pushforward |
| $\langle T, f, r \rangle$ | $T$'nin $f$ ile $r$'deki dilimi | @sec:curr-slicing |
| $\mathbf{F}(T)$, $\mathbf{F}_{\mathbb{Z}}(T)$ | $T$'nin düz normu ve integral akımlarla tanımlanan aynı norm | @sec:curr-flat-norm |
