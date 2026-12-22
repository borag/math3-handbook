---
title: Çözümler
source: content/A5-galois-theory/09-quintic/solutions.md
source_hash: "42bbe158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:quin-general
1. $t_1^2 + t_2^2 + t_3^2 = (t_1 + t_2 + t_3)^2 - 2(t_1t_2 + t_1t_3 + t_2t_3) = e_1^2 - 2e_2$.
2. Bir transpozisyon $\delta$'nın işaretini değiştirir, bir 3-devir ise onu korur. Bu yüzden $K$'nin karakteristiği 2 değilse alt grup $A_3$'tür. Temel teorem gereğince, $E(\delta)$, $A_3$'ün sabit cismidir ve $E$ üzerinde derecesi $[S_3 : A_3] = 2$'dir.
3. Temel teorem bir Galois genişlemesinden başlar. Başlangıçta ne $F/E$'nin Galois olduğunu ne de grubunu biliriz. Artin teoremi ise otomorfizmaların sonlu bir grubundan, burada $S_n$'den, başlar ve bu gruba sahip $F/F^{S_n}$ Galois genişlemesini üretir.
:::

::: answer chk:quin-abel-ruffini
1. Evet. Grubu $S_4$ çözülebilirdir, bu yüzden Galois ölçütüyle (@thm:kumm-criterion) köklerle çözülebilir. Ferrari yöntemi (@thm:kumm-quartic) de formülü verir.
2. $x^5 - 2$ beşinci dereceden polinomu; grubu, mertebesi 20 olan $F_{20}$ grubudur (@prop:kumm-x5-minus-2).
3. $A_5$'in sabit cismi $E(\sqrt\Delta)$'dır. Burada $\sqrt\Delta = \delta = \prod_{i < j}(t_i - t_j)$. $\delta^2 = \Delta$ elemanı $E$'de olduğundan bu cisim $E$'nin bir kök genişlemesidir.
:::

::: answer chk:quin-example
1. Polinom 3 asalına göre bir Eisenstein polinomudur: 3 asalı $-6$ ve $3$'ü böler, baş katsayı 1'i bölmez ve 9, 3'ü bölmez.
2. Değerler $-17$, $8$, $3$, $-2$ ve $23$'tür. İşaretler $(-2, -1)$, $(0, 1)$ ve $(1, 2)$ aralıklarında değişir, bu yüzden en az üç gerçek kök vardır. $5x^4 - 6$ türevinin iki gerçek sıfırı vardır, bu yüzden Rolle teoremiyle en çok üç kök vardır. O hâlde tam üç kök vardır.
3. Bir permütasyonun mertebesi, devir uzunluklarının en küçük ortak katıdır. Uzunlukların toplamı 5'tir ve en küçük ortak katları ancak biri 5 ise 5 olur.
:::

::: answer chk:quin-prime-degree
1. Burada $m = 1$, yani $g = (x^2 + 2)\,x\,(x^2 - 4) = x^5 - 2x^3 - 8x$ ve $f = x^5 - 2x^3 - 8x - 2$. Bu polinom 2 asalına göre bir Eisenstein polinomudur: 2 asalı $-2$, $-8$ ve $-2$'yi böler, 4 ise 2'yi bölmez.
2. 4 derecesi asal değildir. Grubun Cauchy teoremiyle mertebesi 2 olan bir elemanı vardır ama 4-devri olmak zorunda değildir. Bir 4-devir ile bir transpozisyon, mertebesi 8 olan bir grup üretebilir (@exr:quin-s4-not-generated).
3. Hayır. Karmaşık eşlenik alma her kökü sabit bırakır, bu yüzden birim dönüşümü verir, transpozisyon vermez. Grup o zaman başka yollarla bulunur; @fig:quin-cos11 içindeki resimde görülen beşinci dereceden polinomda olduğu gibi.
:::

::: answer chk:quin-solvable
1. On eleman, $b \in \mathbb{Z}/5$ için beş öteleme $k \mapsto k + b$ ve beş $k \mapsto -k + b$ dönüşümüdür. $k \mapsto -k$ dönüşümü 0'ı sabit bırakır, 1 ile 4'ün ve 2 ile 3'ün yerini değiştirir, yani $(1\ 4)(2\ 3)$'tür.
2. Bu $S_4$'ün her elemanı 5 noktasını sabit bırakır, bu yüzden hiçbir eleman 5'i 1'e göndermez.
3. Mertebesi 10 olan bir geçişli alt grup, @thm:quin-transitive-s5 gereğince $D_5$'e eşleniktir ve bu grup çözülebilirdir, bu yüzden beşinci dereceden polinom köklerle çözülebilirdir. @thm:quin-galois-prime gereğince, herhangi iki kök $\alpha, \beta$ için $L = \mathbb{Q}(\alpha, \beta)$'dir.
:::

::: answer chk:quin-beyond
1. Minimal polinom $f(x - 1) = x^5 - 5x^4 + 10x^3 - 10x^2 + x + 5$'tir. $g = x + 1$ ile @prop:quin-bring gereğince parçalanma cismi $x^5 - 4x + 2$ polinomununkiyle aynıdır, bu yüzden grubu $S_5$'tir (@thm:quin-example).
2. $\lambda = 2$ alın, böylece $\lambda^4 = 16$ olur. O zaman $32z^5 + 32z + 32 = 0$, yani $z^5 + z + 1$.
3. Birim eleman 1 verir. Karşılıklı köşelerden geçen 6 eksenin her biri 4 dönme taşır, toplam 24. Karşılıklı yüzlerden geçen 10 eksenin her biri 2 dönme taşır, toplam 20. Karşılıklı ayrıtlardan geçen 15 eksenin her biri 1 dönme taşır, toplam 15.
:::

## Alıştırmalar

::: solution exr:quin-x5-6x-3-roots
$f = x^5 - 6x + 3$ olsun. O zaman $f(-2) = -17$, $f(-1) = 8$, $f(0) = 3$, $f(1) = -2$ ve $f(2) = 23$. Bu yüzden $(-2, -1)$, $(0, 1)$ ve $(1, 2)$ aralıklarının her birinde bir kök vardır. $5x^4 - 6$ türevinin yalnızca $\pm(6/5)^{1/4}$ gibi iki gerçek sıfırı vardır, bu yüzden Rolle teoremiyle $f$'nin en çok üç gerçek kökü vardır. Kökler yaklaşık $-1.6709$, $0.5055$ ve $1.4016$ civarındadır.
:::

::: solution exr:quin-x5-5x-12-irreducible
Evet. Eisenstein ölçütü bir $q$ asalı için $q \mid 5$ ve $q \mid 12$ ister ve hiçbir asal ikisini birden sağlamaz. Bir kaydırma katsayıları değiştirir ama indirgenemezliği değiştirmez, çünkü $h(x) \mapsto h(x - 2)$ dönüşümü $\mathbb{Q}[x]$'in bir halka otomorfizmasıdır. Burada
$$ f(x - 2) = x^5 - 10x^4 + 40x^3 - 80x^2 + 75x - 10 . $$
5 asalı $-10$, $40$, $-80$, $75$ ve $-10$'u böler, 25 ise 10'u bölmez. Böylece $f(x - 2)$, Eisenstein ölçütü gereğince indirgenemezdir, $f$ de öyledir.
:::

::: solution exr:quin-which-transpositions
1. On transpozisyonun hepsi için, çünkü 5 asaldır (@prop:quin-cycle-transposition). Paket bunu doğrular: her $\tau$ için `GroupOrder(5, "(1 2 3 4 5)", tau)` değeri 120'dir.
2. $\{1, 4\}$, $\{2, 5\}$ ve $\{3, 6\}$ ikililerini alın. 6-devir bunları $\{2, 5\}$, $\{3, 6\}$ ve $\{4, 1\}$'e gönderir ve $(1\ 4)$ her ikiliyi kendisine gönderir. Bu yüzden grubun her elemanı üç ikiliyi üç ikiliye gönderir. $(1\ 2)$ transpozisyonu $\{1, 4\}$'ü $\{2, 4\}$'e gönderir ve bu ikililerden biri değildir, bu yüzden grup $S_6$ değildir. Mertebesi 24'tür.
:::

::: solution exr:quin-conjugation-type
Gerçek olmayan kökler eşlenik çiftler hâlinde gelir, çünkü $f(\bar z) = \overline{f(z)}$. Bu yüzden $5 - r$ çifttir ve $r$, 1, 3 ya da 5'tir. Eşlenik alma gerçek kökleri sabit bırakır ve her çiftin iki kökünün yerini değiştirir. $r = 5$ için birim dönüşümdür, $r = 3$ için bir transpozisyondur, $r = 1$ için ayrık iki transpozisyonun çarpımıdır.
:::

::: solution exr:quin-x5-6x-3-group
Polinom 3 asalına göre bir Eisenstein polinomudur, bu yüzden indirgenemezdir. Tam üç gerçek kökü vardır (@exr:quin-x5-6x-3-roots), yani gerçek olmayan tam iki kökü vardır. $p = 5$ ile @thm:quin-prime-two-nonreal gereğince grubu $S_5$'tir. Parçalanma cisminin derecesi $\lvert S_5\rvert = 120$'dir.
:::

::: solution exr:quin-s4-not-generated
1. Köşeleri sırayla $1, 2, 3, 4$ olan kareyi çizin. $(1\ 2\ 3\ 4)$ 4-devri çeyrek turluk bir dönmedir. $(1\ 3)$ transpozisyonu, 2 ve 4'ten geçen köşegene göre yansımadır. İkisi de karenin kenarlarını kenarlara gönderir, bu yüzden grup, karenin mertebesi 8 olan simetri grubunun içindedir. Mertebesi 4 olan dönmeyi ve dönmelerin dışında bir yansımayı içerir, bu yüzden mertebesi 8'dir.
2. $(1\ 2)$'yi $(1\ 2\ 3\ 4)$'ün kuvvetleriyle eşlemek $(2\ 3)$ ve $(3\ 4)$ verir. Komşu transpozisyonlar $S_4$'ü üretir (@prop:alt-transpositions-generate).
3. $\sigma = (1\ 2\ 3\ 4)$ için 1'i 3'e gönderen kuvvet $\sigma^2 = (1\ 3)(2\ 4)$'tür. Bu bir 4-devir değildir, çünkü 2, 4'ü böler, bu yüzden yeniden adlandırma adımı bozulur.
:::

::: solution exr:quin-x5-x-1
1. $5x^4 - 1$ türevi, $a = 5^{-1/4} \approx 0.6687$ için $\pm a$'da sıfır olur. Bu yüzden $f$, $(-\infty, -a)$ üzerinde artar, $(-a, a)$ üzerinde azalır ve $(a, \infty)$ üzerinde artar. Yerel maksimum $f(-a) = a - a^5 - 1 = \tfrac45 a - 1 \approx -0.465$ negatiftir. Bu yüzden $f$, $(-\infty, a]$ üzerinde negatiftir ve $f(1) = -1$, $f(2) = 29$ olduğundan tek bir gerçek kökü vardır ve bu kök $(1, 2)$ içindedir.
2. Tek bir gerçek kök olduğunda iki eşlenik çift vardır, bu yüzden karmaşık eşlenik alma iki transpozisyonun çarpımıdır (@exr:quin-conjugation-type). @thm:quin-example için verilen ispat bir transpozisyon ister ve hiçbir transpozisyon ortaya çıkmaz.
3. 2 modülünde $(x^2 + x + 1)(x^3 + x^2 + 1) = x^5 + 2x^4 + 2x^3 + 2x^2 + x + 1 = x^5 + x + 1$ olur ve $-1 = 1$ olduğundan bu $f$'dir. $\pi$, $(2, 3)$ tipinde bir eleman olsun, yani bir transpozisyon ile ondan ayrık bir 3-devrin çarpımı. O zaman $\pi^3$ transpozisyondur. Grup 5. dereceden geçişlidir, bu yüzden @thm:quin-example için verilen ispattaki gibi bir 5-devir içerir. @prop:quin-cycle-transposition gereğince grup $S_5$'tir. İndirgenemezlik, $f$ 5 modülünde indirgenemez olduğu için geçerlidir. $\beta$, $\mathbb{F}_5$ üzerinde $x^5 - x - 1$'in bir kökü olsun. Frobenius dönüşümü $\beta$'yı $\beta^5 = \beta + 1$'e gönderir, bu yüzden kuvvetleri $\beta$'yı $\beta, \beta + 1, \dots, \beta + 4$ boyunca taşır. Bunlar beş farklı eşleniktir, bu yüzden $\beta$'nın $\mathbb{F}_5$ üzerinde derecesi 5'tir. $f$'nin $\mathbb{Z}$ üzerinde monik çarpanlara ayrılışı, 5 modülünde de bir çarpanlara ayrılış verirdi.
:::

::: solution exr:quin-x5-2-two-roots
$\mathbb{Q}(\alpha, \alpha\zeta)$ cismi $\zeta = (\alpha\zeta)/\alpha$ sayısını içerir, bu yüzden $\alpha\zeta^k$ biçimindeki beş kökün hepsini içeren $\mathbb{Q}(\alpha, \zeta)$ cismini içerir. Parçalanma cisminin içindedir, bu yüzden ona eşittir. Derecesi 20'dir (@prop:kumm-x5-minus-2). $\alpha$ ve $\alpha\zeta$'yı sabit bırakan bir otomorfizma $\zeta$'yı da sabit bırakır, bu yüzden her kökü sabit bırakır ve birim dönüşümdür. Bu, çözülebilir $F_{20}$ grubu için @thm:quin-galois-prime içindeki 2. maddedir.
:::

::: solution exr:quin-cos11
$d_k = \zeta^k + \zeta^{-k}$ yazın. Binom teoremi şunu verir:
$$ c^2 = d_2 + 2, \quad c^3 = d_3 + 3d_1, \quad c^4 = d_4 + 4d_2 + 6, \quad c^5 = d_5 + 5d_3 + 10d_1 . $$
Böylece $c^5 + c^4 - 4c^3 - 3c^2 + 3c + 1 = d_5 + d_4 + d_3 + d_2 + d_1 + 1$ olur. Bu da $1 + \zeta + \dots + \zeta^{10} = 0$'dır. İndirgenemezlik için, $\zeta$, $\mathbb{Q}(c)$ üzerinde $x^2 - cx + 1$'in bir köküdür, bu yüzden $[\mathbb{Q}(\zeta) : \mathbb{Q}(c)] \le 2$ ve $[\mathbb{Q}(c) : \mathbb{Q}] \ge 5$. $c$'nin minimal polinomu bu beşinci dereceden polinomu böler ve derecesi en az 5'tir, bu yüzden bu beşinci dereceden polinomun kendisidir.
:::

::: solution exr:quin-septic
$\pm 1, \pm 3, \pm 5$ noktalarında $\lvert g\rvert \ge 135 > 2$ olduğundan, $f = g - 2$ polinomu orada $g$ ile aynı işaretlidir. $-5, -3, -1, 1, 3, 5$ noktalarındaki işaretler $-, +, -, +, -, +$'dır ve beş değişim vardır. Bu yüzden $f$'nin beş aralığın her birinde bir kökü vardır. $-18$, $24$, $128$ ve $-2$ katsayıları çifttir ve 4, 2'yi bölmez, bu yüzden $f$ 2 asalına göre bir Eisenstein polinomudur ve indirgenemezdir. Tam beş gerçek kökü olduğundan iki gerçek olmayan kökü vardır ve $p = 7$ ile @thm:quin-prime-two-nonreal gereğince grubu, mertebesi 5040 olan $S_7$'dir.
:::

::: solution exr:quin-compute-search
1. `RealRoots`, `TestRealRoots` testinin denetlediği gibi, $x^5 - 4x + 2$ için 3, $x^5 - x - 1$ için 1 ve yedinci dereceden polinom için 5 verir.
2. `Search(20)` 96 üç terimli döndürür. Bunların arasında 2 asalıyla $x^5 - 4x + 2$ ve 3 asalıyla $x^5 - 6x + 3$ vardır. Her biri Eisenstein ölçütü gereğince indirgenemezdir, derecesi asal olan 5'tir ve gerçek olmayan tam iki kökü vardır. Bu yüzden @thm:quin-prime-two-nonreal grubu $S_5$ olarak verir.
3. Başka bir test yapmadan `RealRoots` ile saymak, üç farklı gerçek kökü olan 422 üç terimli verir. Bunların hepsinin indirgenemez olduğu doğru değildir. $b = 0$ iken $x(x^4 + a)$ polinomunun $a < 0$ için $0, \pm\lvert a\rvert^{1/4}$ gibi üç gerçek kökü vardır. Ayrıca $x^5 - 20x - 19$ polinomunun bir kökü $-1$'dir. Bir bilgisayar cebir sistemi 422 üç terimlinin 348'inin indirgenemez olduğunu bulur.
:::

::: solution exr:quin-lean-s5
Lemma, kardinal olarak $5 \le \#(\mathrm{Fin}\ n)$ ister ve `simpa` bunu $5 \le n$ hâline getirir.

```lean
example (n : ℕ) (hn : 5 ≤ n) : ¬ Group.IsSolvable (Equiv.Perm (Fin n)) := by
  apply Equiv.Perm.not_isSolvable
  simpa using hn
```

$n = 5$ için Mathlib'de `Equiv.Perm.not_isSolvable_fin_5` özel durumu da vardır.
:::

::: solution exr:quin-transitive-transposition
Bağıntı yansımalı ve simetriktir. $(i\ j)$ ve $(j\ k)$, $G$'de ve $i \neq k$ ise, $(j\ k)(i\ j)(j\ k) = (i\ k)$ de $G$'dedir, bu yüzden geçişkendir. $\sigma \in G$ için $\sigma(i\ j)\sigma^{-1} = (\sigma(i)\ \sigma(j))$ olur, bu yüzden $\sigma$ her sınıfı bir sınıfın üzerine gönderir. $G$ noktalar üzerinde geçişli olduğundan sınıflar üzerinde de geçişlidir, bu yüzden bütün sınıfların büyüklüğü aynı $s$'tir ve $s$, $p$'yi böler. $G$'deki transpozisyon iki noktalı bir sınıf verir, bu yüzden $s = p$. Böylece bir sınıf bütün noktaları tutar, her transpozisyon $G$'dedir ve $G = S_p$.
:::

::: solution exr:quin-cycle-gcd
$d = b - a$ olsun ve noktaları $n$ modülünde okuyun. $\sigma^j$ ile eşleme $(a\ b)$'yi $(a + j\ \ b + j)$'ye gönderir, bu yüzden $H$ grubu her $(i\ \ i + d)$ elemanını içerir.

$\gcd(d, n) = 1$ ise $\sigma^d$ bir $n$-devirdir, $i \mapsto i + d$. Komşu transpozisyonları $(i\ \ i + d)$, $H$'dedir, bu yüzden $\sigma^d$ boyunca yeniden adlandırdıktan sonra $S_n$'yi üretirler (@prop:alt-transpositions-generate).

$e = \gcd(d, n) > 1$ ise noktaları $e$ modülündeki $e$ sınıfa ayırın. $e \le d < n$ olduğundan, her birinde en az iki nokta bulunan en az iki sınıf vardır. $\sigma$ devri, $i$'nin sınıfını $i + 1$'in sınıfına gönderir ve $a \equiv b \pmod e$ olduğundan $(a\ b)$ her sınıfı korur. Bu yüzden $H$ sınıfları sınıflara gönderir. $(1\ 2)$ transpozisyonu göndermez: 1'in sınıfını, 2'yi ve 1'in sınıfının 1'den farklı bir noktasını içeren bir kümeye gönderir. Bu yüzden $H \neq S_n$.
:::

::: solution exr:quin-solvable-prime
1. $N'$ türetilmiş alt grubu $N$'de karakteristiktir, bu yüzden $G$'de normaldir. $N$ çözülebilir ve aşikâr olmadığından $N' \neq N$ olur ve minimallik $N' = \{e\}$ verir. Yani $N$ değişmelidir. $q$, $\lvert N\rvert$'yi bölen bir asal olsun. $x^q = e$ olan $x$ elemanları $N$'nin karakteristik bir alt grubunu oluşturur ve Cauchy teoremiyle aşikâr değildir. Minimallik gereğince bu alt grup $N$'dir.
2. $g \in G$ için, $gNg^{-1} = N$ olduğundan $g$, $i$'nin $N$-yörüngesini $g(i)$'nin $N$-yörüngesinin üzerine gönderir. $G$ geçişli olduğundan bütün $N$-yörüngelerinin büyüklüğü aynıdır ve bu büyüklük $p$'yi böler. $N \ne \{e\}$ bir noktayı hareket ettirdiğinden bu büyüklük 1 değildir. Bu yüzden $N$ geçişlidir, $p$, $\lvert N\rvert$'yi böler ve $q = p$. Değişmeli geçişli bir grupta, $i$'nin sabitleyeni her $n \in N$ için $n(i)$'yi de sabit bırakır, bu yüzden her noktayı sabit bırakır ve aşikârdır. O zaman yörünge-sabitleyen teoremi gereğince $\lvert N\rvert = p$.
3. Noktaları $\mathbb{Z}/p$ ile numaralandırın, öyle ki $N$'nin bir üreteci $\sigma$, $k \mapsto k + 1$ olsun. $\pi \in G$ için, bir $a \neq 0$ ile $\pi\sigma\pi^{-1} = \sigma^a$ olur, yani $\pi(k + 1) = \pi(k) + a$. $b = \pi(0)$ ile bu $\pi(k) = ak + b$ verir. @thm:quin-galois-prime için verilen ispattaki gibi, iki sabit noktası olan böyle bir dönüşüm birim dönüşümdür.
:::

::: solution exr:quin-general-discriminant
Her $\sigma$, sırasız $\{i, j\}$ ikililerini permüte eder, bu yüzden $\varepsilon(\sigma) = \pm 1$ ile $\sigma(\delta) = \varepsilon(\sigma)\delta$ olur ve $\varepsilon$ bir homomorfizmadır. $(1\ 2)$ için $t_1 - t_2$ çarpanı işaret değiştirir. $k > 2$ için $t_1 - t_k$ ve $t_2 - t_k$ çarpanları yer değiştirir. Bu yüzden $\varepsilon((1\ 2)) = -1$. Bütün transpozisyonlar eşleniktir, bu yüzden $\varepsilon$ her birinde $-1$'dir ve $\varepsilon = \operatorname{sgn}$.

Böylece $A_n$ grubu $\delta$'yı sabit bırakır, tek permütasyonlar ise bırakmaz, çünkü karakteristik 0'da $\delta \neq -\delta$. $A_n$'nin sabit cisminin $E$ üzerindeki derecesi, temel teorem gereğince $[S_n : A_n] = 2$'dir. Bu cisim $E(\delta)$'yı içerir ve $\delta \notin F^{S_n} = E$ olduğundan $E(\delta)$, $E$'ye eşit değildir. Bu yüzden ikisi eşittir. Son olarak $\delta^2$, $S_n$ tarafından sabit bırakılır, bu yüzden $E$'dedir.
:::

::: solution exr:quin-abel1826b
1. $\sigma$, $u \in E$ elemanını sabit bıraktığından $\sigma(r)^p = u = r^p$ olur, bu yüzden $K$'deki bir ilkel $p$. dereceden birim kök $\zeta$ için $\sigma(r) = \zeta^{k(\sigma)}r$ olur. $\sigma$, $\zeta$'yı sabit bıraktığından $\sigma\tau(r) = \zeta^{k(\tau)}\zeta^{k(\sigma)}r$ olur, bu yüzden $k$, $\mathbb{Z}/p$'ye giden bir homomorfizmadır. $r \notin E = F^{S_5}$ olduğundan aşikâr değildir, bu yüzden örtendir.
2. Çekirdek, $S_5$'in indeksi $p$ olan normal bir alt grubudur. $S_5$'in normal alt grupları $\{e\}$, $A_5$ ve $S_5$'tir (@cor:alt-normal-sn), bu yüzden çekirdek $A_5$'tir ve $p = 2$. O zaman $\sigma(r) = \operatorname{sgn}(\sigma)r$ olur, bu yüzden $r/\delta$, $S_5$ tarafından sabit bırakılır ve $E$'dedir.
3. $E(\delta)$ üzerinde aynı akıl yürütme, $A_5$'ten $\mathbb{Z}/q$'ya giden örten bir homomorfizma verir ve bunun çekirdeği $A_5$'in indeksi $q$ olan normal bir alt grubu olurdu. $A_5$ basit olduğundan böyle bir alt grup yoktur. Bu yüzden sonraki her kök $E(\delta)$'dadır ve kule hiçbir zaman $E(\delta)$'dan çıkmaz. Ama $E(\delta)$'nın sabit grubu $t_1$'i hareket ettiren $A_5$ olduğundan $t_1 \notin E(\delta)$.
:::

::: solution exr:quin-ruffini1799
1. Kökler $t_1 + t_2 = -b$ ve $t_1t_2 = c$ eşitliklerini sağlar. Bu yüzden $(t_1 - t_2)^2 = (t_1 + t_2)^2 - 4t_1t_2 = b^2 - 4c$ ve $\sqrt{b^2 - 4c} = \pm(t_1 - t_2)$.
2. Üsleri 2 ve 3 olan $\mathbb{Q} \subseteq \mathbb{Q}(i) \subseteq \mathbb{Q}(i, \sqrt[3]{2})$ kulesini alın. $\mathbb{Q}(\sqrt[3]{2}, \omega)$ parçalanma cisminin grubu $S_3$'tür ve indeksi 2 olan tek bir alt grubu vardır, bu yüzden tek ikinci dereceden alt cismi $\mathbb{Q}(\sqrt{-3})$'tür. Bu cisim $i$'yi içermez. Bu yüzden bu kulenin $i$ kökü, köklerin rasyonel bir fonksiyonu değildir.
3. Galois, köklerin $L$ parçalanma cisminde olmasını istemez. @prop:kumm-radical-galois-closure gereğince kule, $K$ üzerinde Galois olan ve grubu çözülebilir olan bir $M$ kök genişlemesinin içindedir. Kısıtlama $\operatorname{Gal}(M/K)$'yi $\operatorname{Gal}(L/K)$'nin üzerine gönderir ve çözülebilir bir grubun bölüm grubu çözülebilirdir.
:::
