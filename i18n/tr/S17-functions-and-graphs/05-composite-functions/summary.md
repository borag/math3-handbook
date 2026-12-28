---
title: Özet
source: content/S17-functions-and-graphs/05-composite-functions/summary.md
source_hash: "717ba193"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. $g \circ f$ bileşkesinin kuralı $(g \circ f)(x) = g(f(x))$ biçimindedir. İçteki $f$ fonksiyonu önce işler. Tanım kümesi, $f$'nin tanım kümesinde olan ve $f(x)$ değeri $g$'nin tanım kümesinde bulunan $x$ değerlerini içerir.
2. Tablolardan, oklardan ya da grafiklerden bileşke almak için önce $f$'yi, sonra $g$'yi izleyin; her seferinde bir girdiyle ilerleyin.
3. Çıktıların hareketi, $f$'den sonra bir makine koyar: $f(x) + k = (s_k \circ f)(x)$. Girdilerin hareketi, $f$'den önce bir makine koyar: $f(x - h) = (f \circ s_{-h})(x)$.
4. Genel olarak $g \circ f \ne f \circ g$ olur. $ax + b$ ve $cx + d$ doğrusal fonksiyonları, ancak ve ancak $b(c - 1) = d(a - 1)$ ise yer değiştirir.
5. Birleşme özelliği: $h \circ (g \circ f) = (h \circ g) \circ f$. Birim fonksiyon $\mathrm{id}(x) = x$, $f \circ \mathrm{id} = \mathrm{id} \circ f = f$ eşitliğini sağlar.
6. Formülü sadeleştirmeden önce $g \circ f$ bileşkesinin tanım kümesini bulun. Örneğin $(\sqrt x)^2 = x$ eşitliği yalnızca $x \ge 0$ için geçerlidir; $\sqrt{x^2} = |x|$ eşitliği ise bütün $x$ değerleri için geçerlidir.
7. $g \circ f$ bileşkesinin görüntü kümesi, $g$'nin $f$'nin çıktıları üzerindeki değerlerinden oluşur. Dıştaki fonksiyonun tepe noktası, ancak içteki fonksiyon ona ulaşırsa hesaba katılır.
8. Bir fonksiyonu parçalara ayırmak için hangi işlemin en son geldiğini sorun. $a f(b(x - h)) + k$ biçimindeki her birleşik hareket, doğrusal $A$ ve $B$ ile $A \circ f \circ B$ biçimindedir.
9. $g(f(x)) = c$ denklemini çözmek için önce $g(u) = c$ denklemini çözün, sonra $f$'nin görüntü kümesinde bulunan her $u$ için $f(x) = u$ denklemini çözün.
10. Yinelemeler $f^1 = f$ ve $f^{n + 1} = f \circ f^n$ ile verilir. $f^2(x) = f(f(x))$ yinelemesi, $\big(f(x)\big)^2$ karesi değildir.
11. Bir sabit nokta $f(p) = p$ eşitliğini sağlar. Sabit noktalar, $f$'nin grafiğinin $y = x$ doğrusuyla kesiştiği yerlerdir.
12. $a \ne 1$ olmak üzere $f(x) = ax + b$ için sabit nokta $p = \frac{b}{1 - a}$ ve $f^n(x) - p = a^n (x - p)$ olur. $|a| < 1$ için yinelemeler $p$'ye yaklaşır. $|a| > 1$ için, $p$'den başlamıyorlarsa ondan uzaklaşır. $a = -1$ için uzaklık aynı kalır.
13. Bir örümcek ağı şeması yinelemeleri gösterir: düşey olarak $f$'nin grafiğine, sonra yatay olarak $y = x$ doğrusuna gidin ve bunu yineleyin.
