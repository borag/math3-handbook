---
title: "Çekirdekleri ve tümleyenleri hesaplama"
source: content/A15-finite-group-theory/06-frobenius-groups/09-frbg-computing.md
source_hash: "87c68edd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir permütasyon grubu birkaç üreteçle verilir. Bu bir Frobenius grubu mudur ve çekirdeği nedir? Tanım, sabit noktası olmayan bütün elemanları ister. Mertebesi $n(n - 1)$ olan bir grupta bunlar çok sayıda eleman arasında azdır. Onları çok daha hızlı bulabiliriz.

## Algoritma

Tümleyen bir noktanın sabitleyenidir. @prop:frbg-descriptions gereğince iki noktayı yalnızca birim elemanın sabit bıraktığını doğrulamalıyız. Bu, sabitleyenin yörüngelerinden okunabilir. Çekirdek için büyüklüğünü kullanırız: $G = NH$ ve $N \cap H = 1$ olduğundan her $uH$ yan kümesi $N$'nin tam olarak bir elemanını içerir.

::: algorithm alg:frbg-kernel (Çekirdek ve tümleyen)
**Girdi.** $n \ge 2$ noktalı bir $X$ kümesinin, geçişli bir $G$ grubu üreten permütasyonları.

**Çıktı.** $N$ çekirdeği ve $H$ tümleyeni ya da bir noktayı yalnızca birim elemanın sabit bıraktığı cevabı ya da iki noktayı 1'den farklı en az bir elemanın sabit bıraktığı cevabı.

1. Bir $x_0$ noktası seçin. $H$ sabitleyenini Schreier ve Sims algoritmasıyla (@alg:alt-schreier-sims) hesaplayın.
2. $H = 1$ ise durun. $H$'nin $X \setminus \{x_0\}$ üzerindeki en az bir yörüngesinin nokta sayısı $|H|$ değilse, 1'den farklı bir eleman iki noktayı sabit bırakır. Durun.
3. Her $y \in X$ için $u_yx_0 = y$ olan bir $u_y$ üreteçler çarpımı bulun.
4. $K = 1$ ile başlayın. $Kx_0$ yörüngesi $X$ olmadığı sürece bu yörüngenin dışında bir $y$ noktası seçin. $u_yH$ yan kümesinde sabit noktası olmayan $m$ elemanını bulun ve onu $K$'nin üreteçlerine ekleyin.
5. $N = K$'yi ve $H$'yi döndürün.
:::

::: proposition prop:frbg-kernel-correct (Algoritma doğrudur) {lean="none: a statement about an algorithm"}
@alg:frbg-kernel doğru cevabı döndürür. 4. adım en çok $\log_2 n$ üreteç ekler.
:::

::: proof
$H$'nin $X \setminus \{x_0\}$ üzerindeki bir yörüngesinin $|H|$ noktası, ancak ve ancak $H$'nin 1'den farklı elemanları bu yörüngenin hiçbir noktasını sabit bırakmıyorsa vardır. Grup geçişlidir, dolayısıyla iki noktayı sabit bırakan bir eleman, $x_0$'ı ve başka bir noktayı sabit bırakan bir elemanla eşleniktir. Demek ki 2. adımdan sonra @prop:frbg-descriptions önermesindeki ikinci betimleme geçerlidir ve $G$ bir Frobenius grubudur.

$N$ onun çekirdeği olsun. $u_yH$ yan kümesinin tam olarak bir elemanı $N$'nin içindedir ve $y \ne x_0$ olduğundan bu eleman 1 değildir. $u_yH$'nin öteki bütün elemanları $N$'nin dışındadır, dolayısıyla bir sabit noktaları vardır. Demek ki 4. adım $N$'nin elemanını bulur ve her an $K \le N$'dir. Yeni eleman $x_0$'ı $y$'ye gönderir. Demek ki eski $K$ grubunun içinde değildir ve $K$'nin mertebesi en az iki katına çıkar. Sonunda $K$ geçişlidir ve $|K| \ge n = |N|$'dir. Böylece $K = N$'dir.
:::

4\. adımın iki döngüsü Go'da kısadır. Burada `h`, $H$'nin bütün elemanlarının listesidir ve `u[y]`, $u_y$'dir.

```go file=examples/A15/frobenius/frobenius.go region=kernel
var kernel []perm.Perm
for y := 1; y < n; y++ {
    if in(permgroup.Orbit(kernel, 0), y) {
        continue // the subgroup found so far moves 0 to y
    }
    for _, x := range h {
        if m := perm.Mul(u[y], x); FixedPoints(m) == 0 { // u[y] moves 0 to y
            kernel = append(kernel, m)
            break
        }
    }
}
```

2\. adımdan sonra $|H| \le n - 1$'dir. Demek ki bir yan kümedeki arama en çok $n - 1$ permütasyonu çarpar.

::: example ex:frbg-computing-121 (121 nokta üzerindeki grup)
@ex:frbg-sl25 örneğindeki gibi $K \cong \mathrm{SL}_2(5)$ ile $G = \mathbb{F}_{11}^2 \rtimes K$ olsun. Üreteçler iki birim öteleme ile $S$ ve $T$ matrisleridir. Program 120 elemanlı bir sabitleyen ve 120 noktalı bir yörünge bulur. Demek ki $G$ bir Frobenius grubudur ve kesin 2 kat geçişlidir. Çekirdek için yalnızca iki üreteç gerekir. Karşılaştırma için: grubun 14520 elemanı vardır ve bunların yalnızca 120'sinin sabit noktası yoktur.
:::

Testler daha birçok grubun bütün elemanlarını listeler. Sabit noktası olmayan elemanların, 1 ile birlikte, algoritmanın bulduğu alt grup olduğunu doğrular. Bunların arasında, $a$, $m$ modülünde tersinir bir eleman olmak üzere, mertebesi en çok 500 olan bütün $\mathbb{Z}/m \rtimes \langle a \rangle$ Frobenius grupları vardır.

## Mertebesi küçük olan Frobenius grupları

İzomorfizma farkıyla, mertebesi en çok 60 olan kaç Frobenius grubu vardır? Bu bölümün teoremleriyle onları elle bulabiliriz.

$|N| = n$ ve $|H| = d$ olsun. O zaman $d$, $n - 1$'i böler ve $nd \le 60$'tır, dolayısıyla $d \le 7$'dir. Bir tümleyenin mertebesi $pq$ olan alt gruplarının hepsi devirlidir. $d \le 7$ için bu, $H$'nin devirli olması demektir: bu mertebelerdeki öteki gruplar $V_4$ ve $S_3$'tür. @cor:frbg-kernel gereğince $N$ nilpotenttir ve $d$, $N$'nin her $P \ne 1$ Sylow alt grubu için $|P| - 1$'i böler.

$N$ değişmeli midir? Çift sayı olan $d$ için @prop:frbg-even gereğince öyledir. Tek sayı olan $d \ge 3$ için $n \le 20$'dir ve değişmeli olmayan bir $P$ Sylow alt grubunun mertebesi 8 ya da 16'dır.

1. $|P| = 8$ ise $d = 7$'dir. Demek ki $P \setminus \{1\}$'in yedi elemanının hepsi $H$ altında eşleniktir ve hepsinin mertebesi aynıdır, yani 2'dir. O zaman $P$ değişmelidir.
2. $|P| = 16$ ise $d = 3$ ya da $d = 5$'tir ve $nd \le 60$ geriye yalnızca $d = 3$'ü bırakır. $H$ grubu $Z(P)$ ve $P/Z(P)$ üzerinde sabit noktasız etki eder (@prop:frbg-automorphism). Demek ki mertebeleri 3 modülünde 1'dir ve $P$ değişmeli değilse ikisi de 4'tür. O zaman $P$'yi $Z(P)$ ve iki eleman, $x, y$, üretir; $P'$'yi ise $[x, y]$ üretir. $x^2 \in Z(P)$ olduğundan $[x, y]^2 = [x^2, y] = 1$'dir. Demek ki $|P'| = 2$'dir. Ama o zaman $H$, $P'$'nin 1'den farklı elemanını sabit bırakır; bu bir çelişkidir.

Demek ki $N$ değişmelidir. $H$ grubu $N$'nin her karakteristik alt grubu üzerinde sabit noktasız etki eder. Demek ki her karakteristik alt grubun mertebesi $d$ modülünde 1'dir. Bu, örneğin $2x$ elemanlarının mertebesi 2 olan bir grup oluşturduğu $\mathbb{Z}/4$ ve $\mathbb{Z}/4 \times (\mathbb{Z}/2)^2$'yi dışlar. Tablo, koşulu sağlayan bütün değişmeli grupları içerir.

| $d$ | $n$ için sınır | $N$ çekirdekleri | grup sayısı |
| --- | --- | --- | --- |
| 2 | 30 | mertebesi 3 ile 30 arasında tek sayı olan bütün değişmeli gruplar | 18 |
| 3 | 20 | $(\mathbb{Z}/2)^2$, $\mathbb{Z}/7$, $\mathbb{Z}/13$, $(\mathbb{Z}/2)^4$, $(\mathbb{Z}/4)^2$, $\mathbb{Z}/19$ | 6 |
| 4 | 15 | $\mathbb{Z}/5$, $(\mathbb{Z}/3)^2$, $\mathbb{Z}/13$ | 3 |
| 5 | 12 | $\mathbb{Z}/11$ | 1 |
| 6 | 10 | $\mathbb{Z}/7$ | 1 |
| 7 | 8 | $(\mathbb{Z}/2)^3$ | 1 |

Her satırda etki vardır ve $H$'nin bir $h$ üretecinin ve $N$'nin üreteçlerinin seçimi farkıyla tektir. $N$'yi toplamsal yazıyoruz.

1. $|N|$ asal ise $\operatorname{Aut}(N)$ devirlidir, dolayısıyla mertebesi $d$ olan tam olarak bir alt grubu vardır. $d = 2$ için $h(x) = -x$'tir.
2. $d = 3$ için @prop:frbg-automorphism önermesinin 4. maddesi gereğince $x + hx + h^2x = 0$'dır. $(\mathbb{Z}/2)^2$'de ve $(\mathbb{Z}/4)^2$'de $2z$ biçiminde olmayan bir $x$ elemanı alın. O zaman $x$ ve $hx$, $N$'yi üretir ve $h(hx) = -x - hx$'tir. $(\mathbb{Z}/2)^4$'te böyle iki ikili alın.
3. $(\mathbb{Z}/3)^2$ ve $d = 4$ için $h^2$ elemanı mertebesi 2 olan bir otomorfizmadır, dolayısıyla $h(hx) = -x$'tir.
4. $(\mathbb{Z}/2)^3$ ve $d = 7$ için $h$'nin minimal polinomu $x^3 + x + 1$ ya da $x^3 + x^2 + 1$'dir. $h$'ninki ikincisi ise $h^{-1}$'inki birincisidir.

Demek ki mertebesi en çok 60 olan 30 Frobenius grubu vardır. Programın testleri tablonun her öğesi için bir grup kurar ve mertebeleri doğrular.

Bütün bu grupların tümleyeni devirli, çekirdeği değişmelidir. Devirli olmayan bir tümleyenle ortaya çıkan en küçük mertebe, $H = Q_8$ ile 72'dir. Bu, Kısım 6.1'in ikinci grubudur. Değişmeli olmayan bir çekirdekle ortaya çıkan en küçük mertebe 192'dir. @ex:frbg-heisenberg örneğinde $\mathbb{F}_7$'nin yerine $\mathbb{F}_4 = \{0, 1, \omega, \omega^2\}$ koyun ve $\alpha(a, b, c) = (\omega a, \omega b, \omega^2c)$ alın. Bu, mertebesi 64 olan bir çekirdek ve mertebesi 3 olan bir tümleyen verir. Daha küçük bir mertebe olanaklı değildir. Mertebesi 192'den küçük olan ve çekirdeği değişmeli olmayan bir grup için $d \ge 3$ tek sayıdır ve $n < 64$'tür. $N$'nin değişmeli olmayan bir $P$ Sylow alt grubunun mertebesi 8, 16, 27 ya da 32 olurdu. $|Z(P)|$ de $|P/Z(P)|$ de $d$ modülünde 1'dir ve bu, geriye yalnızca yukarıdaki $|P| = 16$, $d = 3$ durumunu bırakır.

::: check chk:frbg-computing
1. @alg:frbg-kernel algoritmasını bir beşgenin köşeleri üzerindeki $D_5$ için elle çalıştırın.
2. $y \ne x_0$ olan her $u_yH$ yan kümesi neden sabit noktası olmayan tam olarak bir eleman içerir?
3. Tabloyu kullanarak mertebesi 42 ve mertebesi 54 olan Frobenius gruplarını listeleyin.
:::
