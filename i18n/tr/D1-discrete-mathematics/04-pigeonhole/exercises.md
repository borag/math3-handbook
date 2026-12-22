---
title: Alıştırmalar
source: content/D1-discrete-mathematics/04-pigeonhole/exercises.md
source_hash: "f35c0259"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pig-direct {level=1}
Her madde için nesneleri ve kutuları adlandırın.

1. Bir çekmecede 10 siyah, 10 beyaz ve 10 kırmızı çorap var. Karanlıkta aynı renkten iki çorap aldığınızdan emin olmak için kaç çorap almalısınız? İki siyah çorap aldığınızdan emin olmak için?
2. Bir sınavda 30 öğrencinin her biri 0 ile 10 arasında bir puan alıyor. En az 3 öğrencinin aynı puanı aldığını gösterin.
3. Herhangi 5 tam sayı arasında farkı 4'e bölünen iki tam sayı olduğunu gösterin.
4. Herhangi 3 tam sayı arasında toplamı çift olan iki tam sayı olduğunu gösterin.
:::

::: exercise exr:pig-ceiling {level=1}
1. $\lceil 5/5 \rceil$, $\lceil 26/5 \rceil$, $\lceil -0.5 \rceil$ ve $\lceil \pi \rceil$ değerlerini hesaplayın.
2. Her gerçek sayı $x$ için $\lceil x \rceil = -\lfloor -x \rfloor$ olduğunu gösterin.
3. $m \ge 0$ ve $n \ge 1$ tam sayıları için $\lceil m/n \rceil = \lfloor (m + n - 1)/n \rfloor$ olduğunu gösterin.
4. $\lceil m/n \rceil$ değerinin $kn \ge m$ koşulunu sağlayan en küçük $k$ tam sayısı olduğunu gösterin. @thm:pigeonhole-general teoreminin neden bu biçimde kullanıldığını açıklayın.
:::

::: exercise exr:pig-patience-hand {level=1}
1. $5, 2, 8, 6, 3, 6, 9, 7, 1, 4$ dizisini @alg:patience-sorting algoritmasına göre destelere dağıtın. Desteleri yazın ve geri bağlantıları izleyerek bir en uzun artan alt dizi bulun.
2. Her terimin işaretini değiştirin ve yeniden dağıtın. Deste sayısı birinci dizi hakkında size ne söyler?
3. $1, \dots, N$ sayılarının hangi permütasyonları tek deste verir? Hangileri $N$ deste verir?
:::

::: exercise exr:pig-party {level=2}
$n \ge 2$ kişilik bir partide bazı kişi ikilileri arkadaştır ve arkadaşlık karşılıklıdır. Partideki iki kişinin partideki arkadaş sayılarının aynı olduğunu gösterin. (İpucu: bu sayılar $\{0, 1, \dots, n - 1\}$ kümesindedir ama 0 ile $n - 1$ ikisi birden ortaya çıkamaz.)
:::

::: exercise exr:pig-sum-pairs {level=2}
1. $\{1, \dots, 2n\}$ kümesinden alınan herhangi $n + 1$ sayı arasında toplamı $2n + 1$ olan iki sayı olduğunu gösterin. $n$ sayının yetmediğini gösterin.
2. $\{1, \dots, 2n\}$ kümesinden alınan herhangi $n + 2$ sayı arasında toplamı $2n$ olan iki sayı olduğunu gösterin. $n + 1$ sayının yetmediğini gösterin.
3. Herhangi 7 tam sayı arasında toplamı ya da farkı 10'a bölünen iki sayı olduğunu gösterin. (İpucu: $r$ ve $10 - r$ kalanlarını aynı kutuya koyun.)
:::

::: exercise exr:pig-triangle-points {level=2}
1. Kenarı 1 olan bir eşkenar üçgenin içine 5 nokta koyun. Bunlardan ikisinin arasındaki uzaklığın en çok $1/2$ olduğunu gösterin.
2. Daha genel olarak, üçgendeki $n^2 + 1$ nokta arasında uzaklığı en çok $1/n$ olan iki nokta bulunduğunu gösterin.
3. En çok $1/2$ uzaklığını zorunlu kılan en küçük nokta sayısı 5 midir? (İpucu: üç köşeye ve merkeze bakın.)
:::

::: exercise exr:pig-lattice-midpoint {level=2}
Düzlemin bir kafes noktası, koordinatları tam sayı olan bir noktadır.

1. Herhangi 5 kafes noktası arasında orta noktası da bir kafes noktası olan iki nokta bulunduğunu gösterin.
2. İçlerinden hiçbir ikisinin orta noktası kafes noktası olmayan 4 kafes noktası verin.
3. Uzayda kaç kafes noktası olursa böyle bir ikili bulunması kesinleşir?
:::

::: exercise exr:pig-decimal-period {level=2}
$0 < a < b$ tam sayılar olsun. $a$'nın $b$'ye uzun bölmesi, $r_0 = a$ ve $r_{k+1}$ de $10 r_k$'nin $b$'ye bölümünden kalan olmak üzere kalanları ve $a/b = 0.d_1 d_2 d_3 \ldots$ açılımının $d_{k+1} = \lfloor 10 r_k / b \rfloor$ basamaklarını üretir.

1. Hiçbir kalan 0 değilse $r_0, \dots, r_{b-1}$ arasında ikisinin eşit olduğunu gösterin.
2. $a/b$ sayısının ondalık açılımının ya bittiğini ya da bir yerden sonra en çok $b - 1$ basamaklık bir bloğu tekrarladığını sonuç olarak çıkarın.
3. $1/7$ ve $1/13$ sayılarının tekrarlanan bloğunu bulun. $b - 1$ sınırına $b = 7$ için ulaşıldığını gösterin.
:::

::: exercise exr:pig-rational-dirichlet {level=2}
$\alpha = a/b$, $b \ge 1$ olan bir rasyonel sayı olsun.

1. $q \ge 1$ olmak üzere $p/q \ne a/b$ kesri için $\lvert \alpha - p/q \rvert \ge 1/(bq)$ olduğunu gösterin.
2. $\lvert \alpha - p/q \rvert < 1/q^2$ eşitsizliğini sağlayan, en sade biçimde yazılmış $p/q$ rasyonel sayılarının yalnızca sonlu sayıda olduğu sonucunu çıkarın.
3. Madde 2'yi ve @cor:pig-dirichlet-infinite sonucunu kullanarak, bir $\alpha$ gerçek sayısının ancak ve ancak $\lvert \alpha - p/q \rvert < 1/q^2$ eşitsizliğini sağlayan sonsuz sayıda $p/q$ rasyonel sayısı varsa irrasyonel olduğunu gösterin.
:::

::: exercise exr:pig-patience-code {level=2 compute=true}
`examples/D1/lis` içindeki `Patience` gibi, @alg:patience-sorting için bir program yazın.

1. Programı, $1, \dots, 7$ sayılarının bütün permütasyonları üzerinde ve rastgele dizilerde, Seidenberg etiketlerinin $O(N^2)$ kuralıyla karşılaştırarak test edin.
2. Tekrarlanan terimleri olan diziler için, programın azalmayan en uzun alt diziyi bulması amacıyla bir karşılaştırmayı değiştirin.
3. Programı $10^6$ sayının rastgele permütasyonları üzerinde zamanlayın. Bulunan uzunluğu $2\sqrt{10^6} = 2000$ ile karşılaştırın.
:::

::: exercise exr:pig-lean {level=2 lean=true}
Mathlib ile Lean'de `Fintype.exists_ne_map_eq_of_card_lt`, `Fintype.card β < Fintype.card α` olan her `f : α → β` için `f x = f y` eşitliğini sağlayan `x ≠ y` bulunduğunu söyler. `Fintype.card_le_of_injective` teoremi, birebir bir `f` için `Fintype.card α ≤ Fintype.card β` olduğunu söyler. `Finite.exists_infinite_fiber` teoremi, sonsuz bir tipten sonlu bir tipe giden bir fonksiyonun sonsuz bir lifi olduğunu söyler.

1. Her `f : Fin 13 → Fin 12` için `f a = f b` eşitliğini sağlayan `a ≠ b` bulunduğunu Lean'de ifade edin ve ispatlayın: 13 kişi arasında ikisinin doğum günü aynı aydadır.
2. Hiçbir `f : Fin (n + 1) → Fin n` fonksiyonunun birebir olmadığını ifade edin ve ispatlayın.
3. Her `f : ℕ → Fin 10` için bir `f ⁻¹' {d}` lifinin sonsuz olduğunu ifade edin ve ispatlayın. Bu, Kısım 6'daki $\pi$ basamakları örneğine karşılık gelir.
:::

::: lean exr:pig-lean
:::

::: exercise exr:pig-erdos-szekeres-full {level=3 source=erdos1935}
1. $a_1, \dots, a_N$ birbirinden farklı olmak zorunda olmayan gerçek sayılar ve $N = rs + 1$ olsun. Uzunluğu $r + 1$ olan azalmayan bir alt dizi ya da uzunluğu $s + 1$ olan kesin azalan bir alt dizi bulunduğunu gösterin.
2. $a_1, \dots, a_{rs}$ birbirinden farklı sayılar olsun ve uzunluğu $r + 1$ olan artan alt dizi ile uzunluğu $s + 1$ olan azalan alt dizi bulunmasın. $1 \le u \le r$ ve $1 \le d \le s$ olan her $(u, d)$ ikilisinin tek bir yerin etiketi olduğunu gösterin.
3. Birbirinden farklı 101 sayıdan oluşan bir dizinin uzunluğu 11 olan bir monoton alt diziye sahip olduğunu gösterin. Uzunluğu 11 olan monoton alt dizisi bulunmayan, birbirinden farklı 100 sayılık bir dizi verin.
4. Düzlemde, hiçbir ikisinin $x$ koordinatı ya da $y$ koordinatı aynı olmayan $rs + 1$ nokta alın. Artan bir fonksiyonun grafiği üzerinde $r + 1$ nokta ya da azalan bir fonksiyonun grafiği üzerinde $s + 1$ nokta bulunduğunu gösterin.
:::

::: exercise exr:pig-dirichlet-full {level=3 source=hardy2008}
1. $\alpha$ irrasyonel ise @thm:dirichlet-approximation eşitsizliğinin kesin olduğunu gösterin: $\lvert q\alpha - p \rvert < 1/(n + 1)$.
2. $1/(n + 1)$ sınırının iyileştirilemeyeceğini gösterin: $\alpha = 1/(n + 1)$ için $1 \le q \le n$ olan her $q$ ve her $p$ tam sayısı $\lvert q\alpha - p \rvert \ge 1/(n + 1)$ verir.
3. $\alpha$ ve $\beta$ gerçek sayılar ve $n \ge 1$ olsun. $1 \le q \le n^2$ olan bir $q$ tam sayısı ve $\lvert q\alpha - p \rvert < 1/n$ ile $\lvert q\beta - p' \rvert < 1/n$ koşullarını sağlayan $p$ ve $p'$ tam sayıları bulunduğunu gösterin. (İpucu: @ex:pig-square-points içindeki gibi, bir birim karedeki $(k\alpha - \lfloor k\alpha \rfloor, k\beta - \lfloor k\beta \rfloor)$ noktalarını kullanın.)
:::

::: exercise exr:pig-random-lis {level=4 source=vershik1977}
$\pi$, $1, \dots, n$ sayılarının rastgele bir permütasyonu olsun ve $n!$ permütasyonun hepsi eşit olasılıklı olsun. $L_n$, $\pi$'nin en uzun artan alt dizisinin uzunluğu, $D_n$ de en uzun azalan alt dizisinin uzunluğu olsun. P1 Olasılık cildindeki gibi, bir sayımın $\mathbb{E}$ ile gösterilen beklenen değerini kullanın: bir sayımlar toplamının ortalaması, sayımların ortalamalarının toplamıdır.

1. $X_k$, uzunluğu $k$ olan artan alt dizilerin sayısı olsun. $\mathbb{E} X_k = \binom{n}{k}/k!$ olduğunu gösterin.
2. $\Pr(L_n \ge k) \le \mathbb{E} X_k \le (e^2 n / k^2)^k$ olduğunu gösterin. (İpucu: $\binom{n}{k} \le n^k/k!$ ve $k^k/k!$ sayısı $e^k$ serisinin bir terimi olduğundan $k! \ge (k/e)^k$.) Her $\varepsilon > 0$ için yeterince büyük bütün $n$ değerlerinde $\mathbb{E} L_n \le (1 + \varepsilon) e \sqrt{n}$ olduğunu sonuç olarak çıkarın.
3. $L_n$ ile $D_n$'nin aynı dağılıma sahip olduğunu ve @thm:erdos-szekeres teoremine göre $L_n D_n \ge n$ olduğunu gösterin. $\mathbb{E} L_n \ge \sqrt{n}$ olduğunu sonuç olarak çıkarın.
4. `examples/D1/lis` içindeki `MeanLongest` programını ya da @exr:pig-patience-code alıştırmasındaki programınızı $n = 10^2, 10^3, 10^4, 10^5$ için çalıştırın ve $\mathbb{E} L_n / \sqrt{n}$ değerini Logan, Shepp, Vershik ve Kerov'un bulduğu limit olan 2 ile karşılaştırın.
:::

## Konuşalım

- Güvercin yuvası ilkesi, bir şehirde iki kişinin saç telinin sayısının aynı olduğunu ispatlar ama o kişileri adlandıramaz. Hiçbir şeyi adlandırmayan bir ispat tam bir ispat mıdır? Kısım 4'teki gibi bir algoritma veren bir ispatla karşılaştırın.
- Bu bölümün her kullanımında zor adım kutuların seçimiydi: kalanlar, tek sayı çarpanları, küçük kareler, ikili etiketler, desteler. İki kullanım seçin ve bir insanın bu kutuları nasıl bulmuş olabileceğini tartışın.
- Sabır sıralaması bir kart oyunudur ve aynı zamanda kendi problemi için en hızlı algoritmalardan biridir. Bir algoritma saklayan başka oyunları ya da bulmacaları tartışın.
- @fig:monotone-subsequence ve @exr:pig-random-lis, tipik bir permütasyonun en kötü durumdan çok daha uzun monoton alt dizilere sahip olduğunu gösterir. En kötü durum ne zaman önemlidir, tipik durum ne zaman?
- Sonsuz güvercin yuvası ilkesi, bir basamağın $\pi$ içinde sonsuz kez göründüğünü söyler ama hangisi olduğunu kimse bilmez. $\pi$ sayısının basamakları hakkında neyi bildiğimizi ve neyi bilmediğimizi tartışın.
