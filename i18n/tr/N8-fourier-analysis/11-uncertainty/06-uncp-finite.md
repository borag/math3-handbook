---
title: "Sonlu gruplarda belirsizlik"
source: content/N8-fourier-analysis/11-uncertainty/06-uncp-finite.md
source_hash: "a2fe1280"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grup üzerinde bir fonksiyonun doğal büyüklüğü, $0$ olmadığı noktaların sayısıdır. $f : \mathbb{Z}/N\mathbb{Z} \to \mathbb{C}$ için $\operatorname{supp} f = \{ j : f(j) \ne 0 \}$ olsun. @def:fagr-fourier tanımının dönüşümünü kullanırız:
$$ \hat f(k) = \frac1N \sum_{j=0}^{N-1} f(j) \, e^{-2\pi i jk/N} , \qquad f(j) = \sum_{k=0}^{N-1} \hat f(k) \, e^{2\pi i jk/N} . $$ {#eq:uncp-dft}
Dönüşümün önündeki sabit bir çarpan desteğini değiştirmez, dolayısıyla bu kısmın sonuçları her normalleştirme için geçerlidir.

::: theorem thm:uncp-donoho-stark (Donoho-Stark eşitsizliği) {lean="none: Mathlib has no Donoho-Stark inequality"}
$f : \mathbb{Z}/N\mathbb{Z} \to \mathbb{C}$ ve $f \ne 0$ olsun. O zaman şu geçerlidir:
$$ |\operatorname{supp} f| \cdot |\operatorname{supp} \hat f| \ge N . $$ {#eq:uncp-donoho-stark}
:::

::: proof
@eq:uncp-dft içinde üçgen eşitsizliği şunu verir:
$$ \max |f| \le |\operatorname{supp} \hat f| \, \max |\hat f| , \qquad \max |\hat f| \le \frac1N |\operatorname{supp} f| \, \max |f| . $$
İkinci sınırı birincide yerine koyun ve $\max |f| > 0$'a bölün.
:::

::: proposition prop:uncp-subgroups (Alt gruplar eşitliği verir) {lean="none: a computation of supports on a cyclic group; Mathlib has no supports of transforms on finite groups"}
$d$, $N$'nin bir böleni, $H = \{0, d, 2d, \dots, N - d\}$ ve $a, m \in \mathbb{Z}/N\mathbb{Z}$ olsun. $f(j) = e^{2\pi i jm/N} \, \mathbf{1}_H(j - a)$ fonksiyonu için $|\operatorname{supp} f| = \frac Nd$ ve $|\operatorname{supp} \hat f| = d$'dir.
:::

::: proof
$a = m = 0$ için $\hat f(k) = \frac1N \sum_{l=0}^{N/d - 1} e^{-2\pi i lk/(N/d)}$'dir. Bu geometrik toplam, $\frac Nd$ sayısı $k$'yi bölüyorsa $\frac Nd$, bölmüyorsa $0$'dır. Demek ki $\hat f$, $\frac Nd$'nin $d$ tane katı üzerinde $\frac1d$'dir. $f$'nin bir ötelemesi $\hat f$'yi modülü $1$ olan bir fonksiyonla çarpar, $e^{2\pi i jm/N}$ çarpanı ise $\hat f$'yi $m$ kadar öteler. İkisi de bir desteğin büyüklüğünü değiştirmez.
:::

@fig:uncp-finite içindeki resim $\mathbb{Z}/12\mathbb{Z}$ üzerinde üç fonksiyonu gösteriyor. $\{0, 3, 6, 9\}$ alt grubu için çarpım $4 \cdot 3 = 12$'dir. $\{0, 1\}$ için $2 \cdot 11 = 22$'dir, çünkü $1 + e^{-2\pi i k/12} = 0$ yalnızca $k = 6$ için olur. $\{0, 1, 2\}$ için, $k = 4$ ve $k = 8$ sıfırlarıyla, $3 \cdot 10 = 30$'dur.

::: figure fig:uncp-finite {fig=n8-uncp-finite width=0.95}
$\{0, 3, 6, 9\}$, $\{0, 1\}$ ve $\{0, 1, 2\}$'nin gösterge fonksiyonları için, $\mathbb{Z}/12\mathbb{Z}$ üzerinde $f$'nin (üst satır) ve $\hat f$'nin (alt satır) destekleri. Dolu noktalar desteğin noktalarıdır. Çarpımlar $12$, $22$ ve $30$'dur.
:::

$N = p$ asal ise alt gruplar yalnızca $\{0\}$ ve bütün gruptur ve daha fazlası doğrudur. Tao 2005'te, $\mathbb{Z}/p\mathbb{Z}$ üzerindeki her $f \ne 0$'ın $|\operatorname{supp} f| + |\operatorname{supp} \hat f| \ge p + 1$ eşitsizliğini sağladığını ispatladı [@tao2005]. İspat, Chebotarev'un $(e^{2\pi i jk/p})$ matrisinin minörleri üzerine bir teoremini kullanır ve onu vermeyiz. Bileşik $N$ için ifade yanlıştır: $\mathbb{Z}/12\mathbb{Z}$ üzerinde yukarıdaki alt grup için $4 + 3 = 7 < 13$'tür.

## Seyrek bir sinyali geri kazanmak

$\hat f$'yi, yitirilen $m$ frekans dışında bildiğimizi ve $f$'nin, bilinmeyen yerlerde, sıfırdan farklı en çok $n$ değeri olduğunu varsayalım. $2nm < N$ ise $f$ belirlidir. $f_1$ ve $f_2$'nin ikisi de uysun ve $u = f_1 - f_2$ olsun. O zaman $|\operatorname{supp} u| \le 2n$ ve $|\operatorname{supp} \hat u| \le m$'dir. Demek ki $u \ne 0$ olsaydı $2nm \ge N$ olurdu. Donoho ve Stark bunu, az sayıda sivri ucu olan bir sinyalin eksik verilerden neden yeniden kurulabildiğini açıklamak için kullandı [@donohostark1989]. Bu akıl yürütme $f$'nin biricik olduğunu gösterir, ama onu bulmak için hızlı bir yol vermez.

::: algorithm alg:uncp-supports ($\mathbb{Z}/N\mathbb{Z}$ üzerinde destekler)
1. girdi: $f(0), \dots, f(N - 1)$ değerleri ve bir $\tau > 0$ toleransı
2. $k = 0, \dots, N - 1$ için $\hat f(k)$'yi @eq:uncp-dft ile hesaplayın
3. $\{ j : |f(j)| > \tau \}$ ve $\{ k : |\hat f(k)| > \tau \}$ kümelerini döndürün
:::

```go file=examples/N8/uncertainty/uncertainty.go region=supports
n := len(f)
for k := range f {
    var c complex128
    for j, y := range f {
        c += y * cmplx.Exp(complex(0, -2*math.Pi*float64(j*k%n)/float64(n)))
    }
    if cmplx.Abs(f[k]) > tau {
        s = append(s, k)
    }
    if cmplx.Abs(c)/float64(n) > tau {
        t = append(t, k)
    }
}
return s, t
```

Yuvarlama hataları bir $0$'ı sıfırdan farklı küçük bir sayıya çevirir, dolayısıyla tolerans gereklidir. $\tau = 10^{-9}$ ile program @fig:uncp-finite içindeki destekleri bulur. $N = 7$ için, boş olmayan kümelerin $2^7 - 1$ gösterge fonksiyonunun hepsini dolaşır. İki büyüklüğün toplamının en küçük değeri $8 = p + 1$'dir.

::: check chk:uncp-finite
1. $\mathbb{Z}/N\mathbb{Z}$ üzerindeki hangi $f$'ler için $|\operatorname{supp} f| = 1$'dir? $\operatorname{supp} \hat f$ nedir?
2. $\mathbb{Z}/12\mathbb{Z}$ üzerindeki bir fonksiyonun desteklerinin büyüklükleri $3$ ve $3$ olabilir mi?
3. Uzunluğu $1000$ olan bir sinyalin sıfırdan farklı en çok $10$ değeri vardır. Kaç frekans yitirilebilir?
:::
