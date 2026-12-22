---
title: Topolojik entropi
source: content/N10-dynamical-systems/10-chaos/02-chao-entropy.md
source_hash: "3f983c6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$'nin bir yörüngesini, $\varepsilon$'dan daha yakın iki noktayı ayırt edemeyen bir aletle $n$ adım boyunca izlediğimizi düşünün. Kaç yörüngeyi birbirinden ayırt edebiliriz? İkiye katlama dönüşümü $D$ için @fig:chao-separated, $j/16$ biçimindeki $16$ noktanın bir kısmı $\frac14$'ten daha yakın olsa da, $\frac14$ çözünürlüğünde $3$ adımda hepsinin birbirinden ayırt edilebildiğini gösteriyor. Her adım küçük bir uzaklığı iki katına çıkarır, bu yüzden ayırt edilebilir yörüngelerin sayısı her ek adımda iki katına çıkar. Topolojik entropi, bu büyümenin hızıdır.

::: figure fig:chao-separated {fig=n10-chao-separated panels=1 width=0.8}
$j/16$ noktaları, $0 \le j \le 15$, $0$ noktasından kesilip açılmış çember üzerinde ikiye katlama dönüşümü altında. Satır $i$, $i = 0, 1, 2$ için $D^i(j/16)$ noktalarını gösterir. Noktaların herhangi ikisi bir satırda en az $\frac14$ kadar birbirinden uzaktır, yani bunlar bir $(3, \frac14)$-ayrılmış küme oluşturur. İki satır yetmez. Vurgulu renkteki $0$, $\frac1{16}$ ikilisi, satır $2$'de köşeli parantezle gösterilen $\frac14$ uzaklığına ulaşır.
:::

$f \colon X \to X$, kompakt bir metrik uzayın sürekli bir dönüşümü olsun. $n \ge 1$ için şunu tanımlayın:
$$ d_n(x, y) = \max_{0 \le i < n} d(f^i(x), f^i(y)) , $$ {#eq:chao-bowen-metric}
Bu, iki yörüngenin ilk $n$ adım boyunca aldığı en büyük uzaklıktır. Bu, $X$ üzerinde bir metriktir ve her $f^i$ sürekli olduğu için $d$ ile aynı topolojiyi verir.

::: definition def:chao-separated (Ayrılmış ve geren kümeler)
$n \ge 1$ ve $\varepsilon > 0$ olsun. $E$ içindeki her $x \ne y$ için $d_n(x, y) \ge \varepsilon$ ise $E \subseteq X$ kümesine bir $(n, \varepsilon)$-**ayrılmış küme** (separated set) denir. Her $x \in X$ için $d_n(x, y) < \varepsilon$ olan bir $y \in F$ varsa $F \subseteq X$ kümesine bir $(n, \varepsilon)$-**geren küme** (spanning set) denir. $s(n, \varepsilon)$, bir $(n, \varepsilon)$-ayrılmış kümenin en büyük nokta sayısı, $r(n, \varepsilon)$ ise bir $(n, \varepsilon)$-geren kümenin en küçük nokta sayısı olsun.
:::

$X$, $d_n$ için kompakt olduğundan iki sayı da sonludur. Hiçbir nokta eklenemeyen bir ayrılmış küme geren kümedir ve bir ayrılmış kümenin herhangi iki noktası birden aynı noktaya $\frac\varepsilon2$'den yakın olamaz. Böylece şu eşitsizlikler geçerlidir:
$$ r(n, \varepsilon) \le s(n, \varepsilon) \le r(n, \tfrac\varepsilon2) . $$ {#eq:chao-r-s}

::: definition def:chao-entropy (Topolojik entropi)
Şu sayıyı ele alın:
$$ h(f, \varepsilon) = \limsup_{n \to \infty} \frac1n \log s(n, \varepsilon) . $$
Bu sayı, $\varepsilon$ küçüldükçe azalmaz. $f$'nin **topolojik entropi**si (topological entropy), $[0, \infty]$ aralığında bir sayı olan $h(f) = \lim_{\varepsilon \to 0} h(f, \varepsilon) = \sup_{\varepsilon > 0} h(f, \varepsilon)$ değeridir.
:::

@eq:chao-r-s sayesinde, $s(n, \varepsilon)$ yerine $r(n, \varepsilon)$ alınsa da aynı limit çıkar. Üst sınırlar genellikle geren kümelerle, alt sınırlar ayrılmış kümelerle ispatlanır. Sonraki örnekte de böyle yapılıyor.

::: example ex:chao-doubling-entropy (İkiye katlama dönüşümü)
$d(x, y) = \min(|x - y|, 1 - |x - y|)$ uzaklığıyla çember üzerinde, ikiye katlama dönüşümü $\frac14$'ten küçük her uzaklığı iki katına çıkarır. $j 2^{-n-1} \ne k 2^{-n-1}$ olan iki nokta en az $2^{-n-1}$ kadar uzaktır ve bu uzaklığı en çok $n - 1$ kez ikiye katlamak onu $\frac14$ veya daha fazlasına getirir. Böylece bu $2^{n+1}$ nokta, @fig:chao-separated içindeki resimde $n = 3$ için olduğu gibi, bir $(n, \frac14)$-ayrılmış küme oluşturur ve $h(D) \ge \log 2$ olur. Tersine, $\varepsilon \le \frac14$ olsun. $d(x, y) < \varepsilon 2^{1-n}$ ise $i < n$ için $d(D^i x, D^i y) = 2^i d(x, y) < \varepsilon$ olur. Böylece $k \varepsilon 2^{1-n}$ noktaları bir $(n, \varepsilon)$-geren küme oluşturur, $r(n, \varepsilon) \le 2^{n-1}/\varepsilon + 1$ olur ve $h(D) = \log 2$ bulunur.
:::

Entropi yalnızca topolojiye bağlıdır. Nedeni, yarı eşleniklik altında büyümemesidir. Aynı topolojiyi veren farklı bir metrik ise bir eşleniklik, yani birim dönüşümü verir.

::: theorem thm:chao-entropy-conjugacy (Entropi ve yarı eşleniklik)
$f \colon X \to X$ ve $g \colon Y \to Y$, kompakt metrik uzayların sürekli dönüşümleri olsun ve $\varphi$, $f$'den $g$'ye bir yarı eşleniklik olsun. O zaman $h(g) \le h(f)$ olur. $\varphi$ bir eşleniklikse $h(g) = h(f)$ olur.
:::

::: proof
$\varepsilon > 0$ olsun. $\varphi$ düzgün sürekli olduğundan, $d(x, x') < \eta$ olduğunda $d(\varphi(x), \varphi(x')) < \varepsilon$ olacak şekilde bir $\eta > 0$ vardır. $F$, $f$ için bir $(n, \eta)$-geren küme olsun. Her $y \in Y$, bir $x$ için $\varphi(x)$'tir ve $i < n$ için $d(f^i x, f^i x') < \eta$ olan bir $x' \in F$ vardır. O zaman şu geçerlidir:
$$ d(g^i(\varphi(x)), g^i(\varphi(x'))) = d(\varphi(f^i x), \varphi(f^i x')) < \varepsilon \qquad (0 \le i < n) . $$
Böylece $\varphi(F)$, $g$ için $(n, \varepsilon)$-geren bir kümedir ve $r_g(n, \varepsilon) \le r_f(n, \eta)$ olur. @eq:chao-r-s ile bu, $s_g(n, 2\varepsilon) \le r_g(n, \varepsilon) \le r_f(n, \eta) \le s_f(n, \eta)$ verir, yani her $\varepsilon$ için $h(g, 2\varepsilon) \le h(f, \eta) \le h(f)$ olur. Bir eşleniklik için aynısını $\varphi^{-1}$'e uygulayın.
:::

Böylece @prop:orb-tent-logistic gereğince $L$ lojistik dönüşümünün entropisi çadır dönüşümünün entropisine eşittir. İzometriler öbür uçtadır.

::: proposition prop:chao-rotation (Dönmelerin entropisi sıfırdır)
Kompakt bir metrik uzayın her izometrisinin entropisi $0$'dır. Özellikle çemberin her $R_\alpha$ dönmesi için $h(R_\alpha) = 0$ olur.
:::

::: proof
Bir izometri için $d_n = d$ olur, yani her $n$ için $s(n, \varepsilon) = s(1, \varepsilon)$ olur ve $\frac1n \log s(n, \varepsilon) \to 0$ bulunur.
:::

İrrasyonel bir dönmenin yörüngeleri yoğundur ve yine de entropisi $0$'dır: pozitif entropi ayrılma ister, bir dönme ise hiçbir şeyi ayırmaz.

Alt kaydırmalar için entropi, Bölüm 8'de hesaplanan kelimelerin büyüme hızıdır.

::: theorem thm:chao-sft-entropy (Sonlu tipte alt kaydırmanın entropisi)
$A$, Perron kökü $\lambda$ olan, $0$ ve $1$'lerden oluşan indirgenemez bir $N \times N$ matrisi olsun. $\Sigma_A$ üzerindeki kaydırmanın entropisi $\log \lambda$'dır. Özellikle $N$ sembollü tam kaydırmanın entropisi $\log N$'dir.
:::

::: proof
$W_m$, uzunluğu $m$ olan izinli kelimelerin sayısı olsun. $A$'nın her satırında bir $1$ vardır, bu yüzden her izinli kelime $\Sigma_A$'nın bir noktasına uzatılabilir. $k \ge 1$ sabitleyin ve $\varepsilon = 2^{-(k-1)}$ olsun. @prop:symb-cylinders gereğince bir $i < k$ yerinde ayrılan noktalar için $d \ge \varepsilon$ olur, her $i \le k$ yerinde aynı olan noktalar için ise $d < \varepsilon$ olur.

Uzunluğu $n + k - 1$ olan her izinli silindirden $\Sigma_A$'nın bir noktasını seçin. Bunlardan herhangi ikisi bir $j < n + k - 1$ yerinde ayrılır ve $i = \max(0, j - k + 1) \le n - 1$ ile $\sigma^i(s)$ ve $\sigma^i(t)$ noktaları $j - i < k$ yerinde ayrılır. Böylece noktalar $(n, \varepsilon)$-ayrılmıştır ve $s(n, \varepsilon) \ge W_{n + k - 1}$ olur. Uzunluğu $n + k$ olan her izinli silindirden bir nokta almak, aynı biçimde bir $(n, \varepsilon)$-geren küme verir, yani $r(n, \varepsilon) \le W_{n + k}$ olur. @eq:symb-growth gereğince sabit her $m$ için $\frac1n \log W_{n + m} \to \log \lambda$ olur, dolayısıyla böyle her $\varepsilon$ için $h(\sigma, \varepsilon) = \log \lambda$ bulunur.
:::

@ex:symb-golden-mean içindeki altın oran kaydırması için entropi $\log \frac{1 + \sqrt5}{2} = 0.4812$'dir. $2$ sembollü tam kaydırmanın entropisi $\log 2$'dir ve ikili basamaklar, ondan ikiye katlama dönüşümü üzerine bir yarı eşleniklik verir. Bu, @ex:chao-doubling-entropy ve @thm:chao-entropy-conjugacy ile uyumludur. Aynı biçimde, kedi dönüşümünün, bu bölümde kurulmayan bir Markov bölüntüsü, $\lambda = \frac{3 + \sqrt5}{2}$ ile $h(f_A) = \log \lambda = 0.9624$ verir [@adler1970].

::: check chk:chao-entropy
1. $d_n(x, y) \le d_{n+1}(x, y)$ olduğunu gösterin ve $s(n, \varepsilon) \le s(n + 1, \varepsilon)$ sonucunu çıkarın.
2. $[0, 1]$ üzerinde $f(x) = x/2$ için $h(f)$ değerini bulun.
3. $3$ sembollü tam kaydırmanın entropisi nedir? $2$ sembolünün kendisinden sonra hiç gelmediği $\Sigma_3$ alt kaydırmasının entropisi nedir?
:::
