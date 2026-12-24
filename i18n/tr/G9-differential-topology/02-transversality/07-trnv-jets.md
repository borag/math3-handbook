---
title: Jetler
source: content/G9-differential-topology/02-transversality/07-trnv-jets.md
source_hash: "b752152c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fonksiyonun kritik noktası, türevi üzerine bir koşuldur. Türevleri genel konuma getirmek için onları bir manifoldda toplar ve bu manifolda giden bir dönüşümü transversal yaparız.

## Boyut 1'de bir resim

$f \colon \mathbb{R} \to \mathbb{R}$ pürüzsüz olsun. $f$'nin 1-jeti, koordinatları $x$, $y$, $p$ olan $\mathbb{R}^3$ uzayındaki $x \mapsto (x, f(x), f'(x))$ eğrisidir. Fonksiyonun, bu eğrinin $p = 0$ düzlemiyle buluştuğu yerde bir kritik noktası vardır. Hız vektörü $(1, f'(x), f''(x))$ olur. Bu yüzden eğri bir kritik noktada düzleme ancak ve ancak $f''(x) \neq 0$ ise transversaldir. $f(x) = x^3$ için $(x, x^3, 3x^2)$ eğrisi düzleme değer. $x^3 - \varepsilon x$ için eğri, $\varepsilon > 0$ ise düzlemi iki kez keser, $\varepsilon < 0$ ise hiç kesmez.

$(x, y(x), p(x))$ biçimindeki her eğrinin bir 1-jet olduğu doğru değildir: eğrinin $p = y'$ koşulunu sağlaması gerekir. $x^3$ fonksiyonunun eğrisini @thm:trnv-homotopy ile itersek eğri transversal olur, ama artık bir fonksiyonun 1-jeti olması gerekmez. Eğriyi değil, fonksiyonu itmeliyiz.

## Jetlerin manifoldu

::: definition def:trnv-jet (Jetler) {lean="none: a definition of this chapter; Mathlib has no manifold of jets"}
$f$ ve $g$, $x \in M$ noktasının komşuluklarında tanımlı, $N$'ye giden pürüzsüz dönüşümler olsun. $f(x) = g(x)$ ise ve $x$ ile $f(x)$ noktalarındaki haritalarda $f$ ve $g$'nin $r$ mertebesine kadar (bu mertebe dahil) bütün kısmi türevleri $x$'te aynıysa, $f$ ile $g$'nin $x$'teki $r$-jetleri aynıdır. $f$'nin sınıfına, $f$ için $x$'te $r$ mertebeli **dönüşümün jeti** (jet of a map) ya da $f$'nin $r$-jeti denir ve bu sınıf $j^r f(x)$ ile yazılır. $M$'nin bütün noktalarındaki bütün $r$-jetlerin kümesi $J^r(M, N)$ olur.
:::

Zincir kuralı gereğince tanım haritalara bağlı değildir. $M$ ve $N$'nin bir harita çifti üzerinde bir $r$-jet; $x$ ile, $y = f(x)$ ile ve $n$ bileşenli, sabit terimsiz bir Taylor polinomunun katsayılarıyla verilir. $m$ değişkenli, derecesi en çok $r$ olan bir polinomun $\binom{m + r}{r}$ katsayısı vardır. Dolayısıyla $J^r(M, N)$'nin haritaları vardır ve bu haritalardaki koordinatların sayısı şudur:
$$ \dim J^r(M, N) = m + n \binom{m + r}{r} $$ {#eq:trnv-jet-dimension}
$M$ ve $N$'nin yeni haritaları için Taylor polinomu, iki koordinat değişiminin Taylor polinomlarıyla bileşkeye sokulur ve $r$ derecesinden sonra kesilir. Yeni katsayılar, eski katsayıların polinomlarıdır ve bu polinomların katsayıları $x$ ve $y$'nin pürüzsüz fonksiyonlarıdır. Bu yüzden değişim pürüzsüzdür ve $J^r(M, N)$ bir manifolddur. Bu manifold Hausdorff'tur: $(x, y)$'si farklı olan jetler $M \times N$ içinde ayrılır, $(x, y)$'si aynı olan jetler ise bir haritanın içinde bulunur. İkinci sayılabilirdir, çünkü sayılabilir sayıda harita çifti onu örter.

$J^0(M, N) = M \times N$ olur. Bir 1-jet, $L \colon T_xM \to T_yN$ doğrusal dönüşümüyle birlikte bir $(x, y, L)$ üçlüsüdür. Ayrıca $\dim J^1(M, N) = m + n + mn$ olur. Haritalarda $j^r f$, $f$'nin türevlerinden oluşur, bu yüzden pürüzsüz bir $M \to J^r(M, N)$ dönüşümüdür.

## Jet transversalliği teoremi

$f$'deki küçük bir değişikliğin $j^r f$'yi verilen bir altmanifolda transversal yaptığını söyleyen teoreme **jet transversalliği teoremi** (jet transversality theorem) denir.

::: theorem thm:trnv-jet (Jet transversalliği teoremi) {lean="none: Mathlib has jets of formal power series, and no manifold of jets"}
$M$ sınırı olmayan kompakt bir manifold, $r \geq 0$ olsun ve $Z_1, Z_2, \dots$, $J^r(M, N)$'nin kapalı olan ya da olmayan, sonlu ya da sayılabilir sayıda altmanifoldu olsun. $f \colon M \to N$ pürüzsüz, $q \geq 0$ ve $\delta > 0$ olsun. $f$'ye pürüzsüz homotop olan öyle bir pürüzsüz $g$ vardır ki $d_q(f, g) < \delta$ ve her $i$ için $j^r g \pitchfork Z_i$ olur.

$Z$ bir altmanifold ve $J^r(M, N)$'nin kapalı bir alt kümesi ise, $j^r g \pitchfork Z$ koşulunu sağlayan $g$ dönüşümleri $C^{r+1}$ topolojisinde bir açık küme oluşturur.
:::

::: proof
*Plan.* $r$ dereceli polinomlar bir noktadaki ilk $r$ türevi istenen her biçimde değiştirebilir. Bu yüzden $f$'yi polinomlarla iteriz ve bütün $r$-jetlerin ailesi bir batırma olur.

*Aile.* $N \subseteq \mathbb{R}^K$ alt küme olarak kapalı olsun ve $\rho \colon U \to N$ retraksiyonu verilsin. $j \colon M \to \mathbb{R}^a$ bir gömme olsun. $\mathcal{P}$, derecesi en çok $r$ olan $\mathbb{R}^a \to \mathbb{R}^K$ polinom dönüşümlerinin vektör uzayı olsun. $M$ kompakt olduğundan, $\mathcal{P}$ içinde $0$ çevresinde öyle bir $B$ açık yuvarı vardır ki bütün $x \in M$ ve $p \in B$ için $f(x) + p(j(x)) \in U$ olur. Şöyle tanımlayalım:
$$ f_p = \rho \circ (f + p \circ j) \colon M \to N , \qquad G(x, p) = j^r f_p(x) . $$ {#eq:trnv-jet-family}

*$G \colon M \times B \to J^r(M, N)$ dönüşümü bir batırmadır.* $\sigma \colon J^r(M, N) \to M$, $x$'teki bir jeti $x$'e göndersin. O zaman $\sigma(G(x, p)) = x$ olur. Bu yüzden, $x$ sabit tutulduğunda $p \mapsto G(x, p)$ dönüşümünün $\sigma^{-1}(x)$ lifine bir batırma olması yeterlidir. Bu dönüşüm iki adımın bileşkesidir.

- İlk adım $p$'yi $f + p \circ j$ dönüşümünün $x$'teki $r$-jetine gönderir. $dj_x$ birebir olduğundan, $j$'nin koordinatlarından bazı $m$ tanesi $x$ yakınında $M$'nin bir haritasını oluşturur. Bu $m$ koordinatın polinomları, $x$'te derecesi en çok $r$ olan her Taylor polinomunu gerçekler. Bu yüzden $p$'den $p \circ j$ dönüşümünün $r$-jetine giden dönüşüm doğrusal ve örtendir, $f$'yi eklemek de onu yalnızca kaydırır.
- İkinci adım, $U$'ya giden bir $u$ dönüşümünün $r$-jetini $\rho \circ u$ dönüşümünün $r$-jetine gönderir. $\rho$'nun doğrusal bir izdüşüm olduğu haritalarda bu adım katsayıların bazılarını unutur. Bu yüzden bir batırmadır.

*Son.* $G$ bir batırma olduğundan her $Z_i$'ye transversaldir. @thm:trnv-parametric gereğince hemen her $p \in B$, bütün $i$ için $j^r f_p \pitchfork Z_i$ verir. $p \to 0$ için $d_q(f_p, f) \to 0$ olur, bu yüzden küçük bir $p$ ile $g = f_p$ alabiliriz. Homotopi, $h$ basamağıyla birlikte $f_{h(t)p}$ olur.

*Açık küme.* $J^r(M, N)$'yi @thm:msrd-whitney ile bir Öklid uzayının kapalı bir alt kümesi olarak gömelim. $M$ ve $N$'nin haritalarında, bu uzaya giden $j^r g$ dönüşümü $x$'in ve $g$'nin $r$ mertebesine kadar (bu mertebe dahil) türevlerinin pürüzsüz bir fonksiyonudur. Kompakt kümeler üzerinde bu fonksiyon ve birinci türevleri, @def:trnv-c1-topology sonrasında olduğu gibi, düzgün süreklidir. Bu yüzden $d_{r+1}(g, g')$ küçükse $d_1(j^r g, j^r g')$ de küçüktür. Şimdi @thm:trnv-stability teoremini $M \to J^r(M, N)$ dönüşümlerine uygulayalım.
:::

Kompakt olmayan bir $M$ için $j^r g \pitchfork Z$ koşulunu sağlayan dönüşümler, güçlü topolojide yine [[residual-set|rezidüel]] ve yoğun bir kümedir [@hirsch1976, Bölüm 3].

::: check chk:trnv-jets
1. $\dim J^2(\mathbb{R}^2, \mathbb{R})$ değerini bulun ve koordinatları adlandırın.
2. $J^2(\mathbb{R}, \mathbb{R})$'nin hangi alt kümesi $f' = f'' = 0$ olan noktaları betimler ve bu alt kümenin koboyutu kaçtır? @thm:trnv-jet, çember üzerindeki fonksiyonlar için böyle noktalar hakkında ne söyler?
3. İspatta $r = 1$ için sabit $p$ itmeleri neden yetmez?
:::
