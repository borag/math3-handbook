---
title: Jensen formülü
source: content/N5-complex-analysis/11-entire/05-ent-jensen.md
source_hash: "9ba9ecfe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Derecesi $n$ olan bir polinom $|z|^n$ gibi büyür ve $n$ sıfırı vardır. Tam fonksiyonlar için aynı bağ daha zayıf bir biçimde sürer: çok sayıda sıfır hızlı büyümeyi zorunlu kılar. Jensen formülü bunu kesin hâle getirir. Bu formül, sıfırlarla düzeltilmiş hâliyle $\log |f|$ için [[mean-value-property]] demektir.

## Formül

$|a| < r$ için şu Möbius dönüşümünü ele alın:
$$ \beta_a(z) = \frac{r (z - a)}{r^2 - \bar a z} $$
Bu dönüşümün sıfırı $a$'dır, kutbu $r^2/\bar a$ kapalı $\bar D(0, r)$ diskinin dışındadır ve $|z| = r$ çemberi üzerinde modülü $1$'dir. Gerçekten, $|z| = r$ için $r^2 = z \bar z$ olduğundan $r^2 - \bar a z = z (\bar z - \bar a)$ ve $|r^2 - \bar a z| = r |z - a|$ olur. $r = 1$ için bu dönüşümler @eq:conf-phi içindeki $\varphi_a$ dönüşümleridir.

::: theorem thm:ent-jensen (Jensen formülü)
$f$, $\bar D(0, r)$ kümesini içeren bir açık kümede holomorf olsun; $f(0) \ne 0$ olsun ve $|z| = r$ çemberi üzerinde sıfırı bulunmasın. $a_1, \dots, a_N$, $f$'nin $D(0, r)$ içindeki sıfırları olsun ve her sıfır mertebesi kadar tekrarlansın. O zaman şu eşitlik geçerlidir:
$$ \log |f(0)| + \sum_{k=1}^{N} \log \frac{r}{|a_k|} = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt . $$ {#eq:ent-jensen}
:::

::: proof
$g = f / (\beta_{a_1} \cdots \beta_{a_N})$ olsun. $f$'nin diskteki her sıfırı bir $\beta_{a_k}$ çarpanının sıfırıyla sadeleşir, bu yüzden $g$'nin orada kaldırılabilir tekil noktaları vardır (@prop:cif-factor). $\beta_{a_k}$ çarpanlarının kutupları, $g$'nin $\bar D(0, r)$ dışında sıfırlarını verir. Çember kompakttır, bu yüzden $R > r$ olan bir $D(0, R)$ diskinde $g$ holomorftur ve sıfırı yoktur. @cor:cint-log-simply-connected gereğince orada $g = e^{h}$ olur ve $\log |g| = \operatorname{Re} h$ harmoniktir. Harmonik fonksiyonlar için ortalama değer teoremi (@thm:harm-mean-value) gereğince şu eşitlik geçerlidir:
$$ \log |g(0)| = \frac{1}{2\pi} \int_0^{2\pi} \log |g(re^{it})| \, dt = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt , $$
çünkü çember üzerinde $|\beta_{a_k}| = 1$'dir. Merkezde $|\beta_{a_k}(0)| = |a_k|/r$ olduğundan $\log |g(0)| = \log |f(0)| + \sum_k \log \frac{r}{|a_k|}$ bulunur.
:::

::: lean thm:ent-jensen
:::

@eq:ent-jensen ile verilen **Jensen formülü** (Jensen's formula), $f$'nin çember üzerinde sıfırları olduğunda da geçerlidir. Bu durumda integral has olmayan bir integraldir ama yakınsar (@exr:ent-jensen-proof). Diskte sıfırı olmayan bir $f$ için formül, harmonik $\log |f|$ fonksiyonunun ortalama değer özelliğidir. Her sıfır, sol tarafa $\log(r/|a_k|)$ pozitif terimini ekler.

Bir polinom için formül tek bir olguya iner: $|z| = r$ çemberi üzerinde $\log |z - a|$ fonksiyonunun ortalaması $\log \max(r, |a|)$'dır. @fig:ent-jensen içindeki resim, birim çemberin içinde iki sıfırı, dışında bir sıfırı olan bir örneği gösteriyor.

::: figure fig:ent-jensen {fig=n5-ent-jensen width=0.84 panels=2}
(a) $p(z) = (z - \frac{1}{2})(z + 0.3i)(z - 2)$ polinomunun birim çemberin içindeki $\frac{1}{2}$ ve $-0.3i$ sıfırları ile dışındaki $2$ sıfırı. (b) $0 \le t \le 2\pi$ için $\log |p(e^{it})|$ fonksiyonu ve ortalaması $\log 2 = 0.693$ (kesikli çizgi). @eq:ent-jensen eşitliğinin sol tarafı $\log 0.3 + \log 2 + \log \frac{10}{3} = \log 2$'dir.
:::

## Sıfırları saymak

$n(t)$, $f$'nin $D(0, t)$ içindeki sıfırlarının mertebeleriyle sayılmış sayısı olsun. Bu, sıfırların [sayma fonksiyonu]{.idx}dur. $|a_k| < r$ olan bir $a_k$ sıfırı, $|a_k| < t < r$ için $n(t)$ içinde sayılır, bu yüzden şu eşitlik geçerlidir:
$$ \int_0^r \frac{n(t)}{t} \, dt = \sum_{|a_k| < r} \int_{|a_k|}^{r} \frac{dt}{t} = \sum_{|a_k| < r} \log \frac{r}{|a_k|} . $$
Jensen formülü şu biçimi alır:
$$ \int_0^r \frac{n(t)}{t} \, dt = \frac{1}{2\pi} \int_0^{2\pi} \log |f(re^{it})| \, dt - \log |f(0)| . $$ {#eq:ent-jensen-counting}
Sağ taraf en çok $\log M(r) - \log |f(0)|$ kadardır; burada $M(r) = \max_{|z| = r} |f(z)|$'dir. Yani $f$'nin büyümesi için bir sınır, sıfırların sayısı için de bir sınır verir. @sec:ent-order kısmında bu gözlem @prop:ent-zero-count önermesine dönüşüyor.

Aynı biçimde, $\mathbb{D}$ üzerinde $|f| \le 1$ ve $f(0) \ne 0$ ise @eq:ent-jensen, her $r < 1$ için $\sum_{|a_k| < r} \log \frac{r}{|a_k|} \le -\log |f(0)|$ sonucunu verir. @sec:ent-blaschke kısmında bu sınır kullanılıyor.

## Formülü kontrol etmek

Çemberin eşit aralıklı $m$ noktasındaki yamuk kuralı, @eq:ent-jensen eşitliğinin sağındaki ortalamayı hesaplar.

::: algorithm alg:ent-jensen (Jensen formülünün iki tarafı)
Girdi: $c \ne 0$ ve $p(0) \ne 0$ olan bir $p(z) = c \prod_k (z - a_k)$ polinomu, $|z| = r$ çemberi üzerinde kökü bulunmayan bir $r$ yarıçapı ve bir $m$ düğüm sayısı.

1. $j = 0, \dots, m - 1$ için $z_j = re^{2\pi ij/m}$ olsun. Ortalama $\frac{1}{m} \sum_j \log |p(z_j)|$ olur.
2. Sol taraf, $\log |p(0)|$ ile $|a_k| < r$ olan her kök için $\log(r/|a_k|)$ değerlerinin toplamıdır.
:::

```go file=examples/N5/products/products.go region=jensen
for k := 0; k < m; k++ {
    z := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(m))
    mean += math.Log(cmplx.Abs(p.Eval(z)))
}
mean /= float64(m)
right = math.Log(cmplx.Abs(p.Eval(0)))
for _, a := range p.Roots {
    if cmplx.Abs(a) < r {
        right += math.Log(r / cmplx.Abs(a))
    }
}
return mean, right, nil
```

@fig:ent-jensen içindeki polinom ve $r = 1$ için, ortalamanın hataları $m = 8$, $16$ ve $32$ değerlerinde $9.9 \cdot 10^{-4}$, $1.9 \cdot 10^{-6}$ ve $1.5 \cdot 10^{-11}$'dir. Hatalar $2^{-m}$ gibi azalır. Nedeni, $|a| < 1$ için $\log |e^{it} - a| = -\operatorname{Re} \sum_{k \ge 1} \frac{a^k e^{-ikt}}{k}$ serisidir: $m$ düğümlü kural, $k < m$ olan terimlerin integralini kesin olarak hesaplar. $\frac{1}{2}$ ve $2$ kökleri, ikisi de $\frac{2^{-m}}{m}$ büyüklüğünde hatalar bırakır.

::: check chk:ent-jensen
1. $0 < |a| < r$ olan $f(z) = z - a$ için @eq:ent-jensen eşitliğini kontrol edin.
2. $f$ tam fonksiyon olsun, $f(0) = 1$ olsun ve $|f(z)| \le e^{|z|}$ olsun. Her $r > 0$ için $f$'nin $D(0, r)$ içinde en çok $er$ sıfırı olduğunu gösterin. İpucu: $\int_r^{er} \frac{n(t)}{t} \, dt$ integralini $n(r)$ ile alttan sınırlayın.
3. @thm:ent-jensen ispatının neresinde $f$'nin çember üzerinde sıfırı olmadığını kullanıyoruz?
:::
