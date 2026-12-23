---
title: "İstisnalar"
source: content/N16-ergodic-theory/06-continued-fraction-digits/08-gkm-exceptions.md
source_hash: "9653359b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teoremler hangi sayılar için geçerli değildir? Karesel irrasyonel, bazı $A \ne 0$, $B$ ve $C$ tam sayıları için $A x^2 + B x + C = 0$ olan irrasyonel bir $x$ sayısıdır. @exr:gkm-quadratic gereğince bunlar tam olarak basamakları bir yerden sonra yinelenen sayılardır. Demek ki basamakları sınırlıdır ve sınırdan büyük bütün basamakların sıklığı $0$'dır. Demek ki hiçbir karesel irrasyonelin sıklıkları @cor:gkm-frequencies içindekiler değildir.

::: example ex:gkm-e (e sayısı)
$e - 2$'nin basamakları $1, 2, 1, \ 1, 4, 1, \ 1, 6, 1, \dots$'dir [@euler1744]. İlk $3N$ basamağın çarpımı $2 \cdot 4 \cdots 2N = 2^N N!$'dir. $N! \ge (N/3)^N$ gereğince geometrik ortalamaları en az $(\frac{2N}{3})^{1/3}$'tür ve bu $\infty$'a ıraksar. $10$, $100$ ve $1000$ basamak için geometrik ortalama $1.473$, $2.943$ ve $6.270$'tir. @eq:gkm-recurrence gereğince $q_n \ge a_1 a_2 \cdots a_n$'dir. Demek ki $\frac1n \log q_n \to \infty$ da olur. O zaman @eq:gkm-length gereğince $\frac1n \log m(I_n) \to -\infty$ olur ve @thm:gkm-lochs ispatındaki üst sınır $\frac{d_n}{n} \to 0$ verir. Demek ki $e$, Kısım 6.5'in bütün teoremleri için bir istisnadır.
:::

::: definition def:gkm-badly-approximable (Kötü yaklaşılabilir sayı)
Bütün $\frac pq$ kesirleri için $\lvert x - \frac pq \rvert \ge \frac{c}{q^2}$ koşulunu sağlayan bir $c > 0$ varsa irrasyonel $x$ sayısına **kötü yaklaşılabilir sayı** (badly approximable number) denir.
:::

::: proposition prop:gkm-badly-approximable (Sınırlı basamaklar)
İrrasyonel bir sayı, ancak ve ancak basamakları sınırlıysa kötü yaklaşılabilirdir. Kötü yaklaşılabilir sayıların kümesinin ölçüsü $0$'dır.
:::

::: proof
$x \in X$ alabiliriz. Bütün kesirler için $\lvert x - \frac pq \rvert \ge \frac{c}{q^2}$ olsun. O zaman @eq:gkm-error, $\frac{1}{a_{n+1} q_n^2} > \frac{c}{q_n^2}$ verir, dolayısıyla her $n \ge 0$ için $a_{n+1} < \frac1c$'dir. Tersine, bütün $n \ge 1$ için $a_n \le M$ olsun. @eq:gkm-error gereğince her yakınsayan $\lvert x - \frac{p_n}{q_n} \rvert \ge \frac{1}{(M + 2) q_n^2}$ eşitsizliğini sağlar. En sade biçimde olup yakınsayan olmayan bir $\frac pq$ kesri, @lem:gkm-legendre gereğince $\lvert x - \frac pq \rvert \ge \frac{1}{2q^2}$ eşitsizliğini sağlar. Demek ki $c = \frac{1}{M + 2}$ işe yarar.

$b_n = M + 1$ ile @thm:gkm-borel-bernstein gereğince hemen hemen her $x$'in $M$'den büyük bir basamağı vardır. Demek ki basamakları en çok $M$ olan sayılar sıfır ölçülü bir küme oluşturur. $M$ üzerinden birleşimi alın.
:::

Demek ki bütün karesel irrasyoneller kötü yaklaşılabilirdir, $e$ ise değildir. Bu sıfır ölçülü küme sayılabilir değildir: $1$ ve $2$ basamaklarından oluşan her dizi bir eleman verir.

Ünlü sayıların çoğu için hiçbir şey ispatlanmamıştır. $\pi$'nin basamaklarının sınırlı olup olmadığı bilinmemektedir ve bu soru, derecesi $2$'den büyük olan her gerçek cebirsel sayı için çözülmemiştir ([@shallit1992] derlemesine bakın). $\sqrt[3]{2}$'nin ilk $9782$ basamağı rastgele bir sayınınkiler gibi görünür (@exr:gkm-cube-root). Ama bir hesap yalnızca sonlu sayıda basamak gösterir ve sonlu sayıda basamağın herhangi bir değişikliği bu bölümün bütün limitlerini korur. Demek ki hiçbir hesap, bir sayının yasaya uyduğunu ispatlayamaz ya da çürütemez.

::: check chk:gkm-exceptions
1. $x = [0; 1, 1, 1, \dots]$ için $\frac1n \log q_n$'nin limiti nedir?
2. $\sqrt 3$, $e$ ve $\frac{1 + \sqrt 5}{2}$'den hangileri kötü yaklaşılabilirdir?
3. Basamakları sınırsız olan ve $1$ basamağının sıklığı $1$ olan bir sayı bulun.
:::
