---
title: "Özet"
source: content/G13-schemes/09-line-bundles-and-divisors/summary.md
source_hash: "f7ee670e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir tersinir demet, rankı $1$ olan yerel serbest demettir. Sınıflar $\operatorname{Pic}(X)$ grubunu oluşturur ve onları bir örtünün ortak kısımları üzerindeki tersinir elemanlar betimler (@prop:lbd-transition). Bir $A$ Dedekind bölgesi için $\operatorname{Pic}(\operatorname{Spec} A) \cong \operatorname{Cl}(A)$'dır (@prop:lbd-dedekind).
- Tam kapalı bir Noether tamlık bölgesi, yüksekliği $1$ olan asallardaki yerelleştirmelerinin kesişimidir (@thm:lbd-intersection). Demek ki normal bir şema üzerinde bir fonksiyonun kutupları için yalnızca koboyut bir önemlidir.
- Bir rasyonel fonksiyonun, sıfırlarından ve kutuplarından oluşan sonlu bir böleni vardır. Sınıf grubu, bu bölenler modülünde $\operatorname{Div}(X)$'tir. Çarpanlamanın tek türlü olduğu bir halka için $0$, $\mathbb{P}^n_k$ için $\mathbb{Z}$'dir (@thm:lbd-class-pn).
- Kapalı bir alt kümenin çıkarılması bir tam dizi verir (@prop:lbd-open). Açık kümenin sınıf grubu $0$ ise tersinir elemanları bütün bağıntıları verir (@prop:lbd-class-open).
- Bir tamlık şeması üzerinde, esas olanlar modülünde Cartier bölenleri doğru demetleridir (@thm:lbd-cartier-pic). Efektif Cartier bölenleri düzenli kesitlerin sıfır şemalarıdır (@prop:lbd-zeros).
- Noether ve normal bir tamlık şeması üzerinde $\operatorname{Pic}(X) \subseteq \operatorname{Cl}(X)$'tir ve eşitlik ancak ve ancak $X$ yerel faktöriyel ise geçerlidir (@thm:lbd-factorial). Kuadrik koni üzerinde bu gruplar $0$ ve $\mathbb{Z}/2$'dir (@prop:lbd-cone).
- $\mathbb{P}^n_A$'ya bir morfizma, onu üreten $n + 1$ kesitiyle birlikte bir tersinir demettir (@thm:lbd-maps).
- Bir Noether halkası üzerinde sonlu tipli bir şema için $\mathcal{L}$, ancak ve ancak bir kuvveti çok bol ise boldur (@thm:lbd-ample).
- Bir morfizma, $Z$'nin idealini tersinir yapıyorsa $Z$'nin patlatması üzerinden yalnız bir biçimde geçer (@thm:lbd-blow-up).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Pic}(X)$ | $X$ üzerindeki tersinir demetlerin, izomorfizma farkıyla, grubu | @sec:lbd-picard |
| $\mathcal{L}^\vee$ | bir tersinir demetin duali | @sec:lbd-picard |
| $v_Y(f)$ | $f$'nin $Y$ asal böleni boyunca mertebesi | @sec:lbd-weil |
| $\operatorname{Div}(X)$, $\operatorname{Cl}(X)$ | Weil bölenleri grubu ve sınıf grubu | @sec:lbd-weil |
| $\operatorname{div} f$ | bir rasyonel fonksiyonun böleni | @sec:lbd-weil |
| $D \sim E$ | bölenlerin doğrusal denkliği | @sec:lbd-weil |
| $\mathcal{K}$ | fonksiyon cisminin sabit demeti | @sec:lbd-cartier |
| $\mathcal{O}_X(D)$ | bir Cartier böleninin demeti | @sec:lbd-cartier |
| $1_D$ | $\mathcal{O}_X(D)$'nin kanonik kesiti | @sec:lbd-cartier |
| $Z(s)$ | bir kesitin sıfır şeması | @sec:lbd-cartier |
| $[D]$ | bir Cartier böleninin Weil böleni | @sec:lbd-factorial |
| $(s_0 : \dots : s_n)$ | kesitlerin verdiği, $\mathbb{P}^n$'ye giden morfizma | @sec:lbd-maps |
| $\mathcal{O}(a, b)$ | projektif uzayların bir çarpımı üzerindeki $p^\ast\mathcal{O}(a) \otimes q^\ast\mathcal{O}(b)$ demeti | @sec:lbd-ample |
| $\mathcal{I}\mathcal{O}_T$ | bir kapalı alt şemanın ters görüntüsünün ideal demeti | @sec:lbd-blow-up |
| $\deg(D)$ | bir eğri üzerindeki bir bölenin derecesi | @sec:lbd-computing |
