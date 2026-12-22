---
title: Genel tanım
source: content/P1-probability/04-expectation/03-exp-general.md
source_hash: "3a047b69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir otobüs durağında, durumların yarısında siz vardığınızda otobüs zaten oradadır ve 0 dakika beklersiniz. Aksi hâlde $[0, 10]$ üzerinde düzgün dağılmış bir süre beklersiniz. $W$ bekleme süresi için $\mathbb{P}(W = 0) = \frac12$ olur, bu yüzden $W$'nin yoğunluğu yoktur. $W$ sayılamayacak kadar çok değer alır, bu yüzden kesikli de değildir. Dağılım fonksiyonunun 0'da bir sıçraması ve $[0, 10]$ üzerinde bir rampası vardır. $\frac12 \cdot 0 + \frac12 \cdot 5 = 2.5$ dakikalık cevap doğaldır ama iki tanımımızdan hiçbiri onu vermez.

Bütün rastgele değişkenler için tek bir tanıma ihtiyacımız var. Fikir, @sec:exp-densities kısmındaki otobüs örneğindeki fikirdir: değişkeni bir ızgaraya doğru aşağı yuvarlayın, sonlu ağırlıklı ortalamayı alın ve ızgarayı inceltin. Henri Lebesgue integrali 1902'de bu fikir üzerine kurdu [@lebesgue1902]. Andrey Kolmogorov da 1933'te beklenen değeri her olasılık uzayında tanımlamak için bu fikri kullandı [@kolmogorov1933].

## Aşağı yuvarlama

$n = 1, 2, 3, \ldots$ ve $x \ge 0$ gerçek sayısı için şunu tanımlayın:
$$ \psi_n(x) = \min\big(n, \ 2^{-n} \lfloor 2^n x \rfloor\big) . $$
Böylece $\psi_n$, $x$'i $2^{-n}$ adımlı ızgaraya doğru aşağı yuvarlar ve sonucu $n$'de keser. $\psi_n$ fonksiyonu $0, 2^{-n}, 2 \cdot 2^{-n}, \ldots, n$ olmak üzere sonlu sayıda değer alır. Tanımdan üç sonuç çıkar.

1. $0 \le \psi_n(x) \le x$.
2. $\psi_n(x) \le \psi_{n+1}(x)$, çünkü $\lfloor 2^{n+1} x \rfloor \ge 2 \lfloor 2^n x \rfloor$.
3. $\psi_n(x) \to x$: $n \ge x$ için kesme uygulanmaz ve $0 \le x - \psi_n(x) < 2^{-n}$.

$X \ge 0$ bir rastgele değişken olsun. O zaman $X_n = \psi_n(X)$, sonlu sayıda değeri olan bir rastgele değişkendir. $\{X_n = n\}$ olayı $\{X \ge n\}$'dir ve $v = k 2^{-n} < n$ için $\{X_n = v\}$ olayı $\{v \le X < v + 2^{-n}\}$'dir. Dolayısıyla $\mathbb{E}[X_n]$, @def:expectation-discrete gereğince sonlu bir toplamdır. Üç sonuca göre $X_n$ değişkenleri $n$ ile artar ve her sonuçta $X$'e yakınsar, $\mathbb{E}[X_n]$ ortalamaları da $n$ ile artar.

## Tanım

::: definition def:expectation-general (Bir rastgele değişkenin beklenen değeri)
$X \ge 0$, bir olasılık uzayında tanımlı bir rastgele değişken olsun. Beklenen değeri, artan bir dizinin şu limitidir:
$$ \mathbb{E}[X] = \lim_{n \to \infty} \mathbb{E}[\psi_n(X)] \in [0, \infty] $$
Şimdi $X$ herhangi bir rastgele değişken olsun ve $X^+ = \max(X, 0)$ ile $X^- = \max(-X, 0)$ alalım. Böylece $X = X^+ - X^-$ ve $|X| = X^+ + X^-$ olur. $\mathbb{E}[|X|] < \infty$ olduğunda $X$'e **integrallenebilir** (integrable) deriz. O zaman $\mathbb{E}[X^+]$ ve $\mathbb{E}[X^-]$ sonludur ve $X$'in beklenen değeri şudur:
$$ \mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-] . $$
:::

::: lean def:expectation-general
:::

$X$'in beklenen değeri, $X$'in $\Omega$ üzerinde $\mathbb{P}$ ölçüsüne göre integralidir ve $\int_\Omega X \, d\mathbb{P}$ diye de yazılır. Her $\mathbb{E}[\psi_n(X)]$ yalnızca $\mathbb{P}(a \le X < b)$ ve $\mathbb{P}(X \ge n)$ olasılıklarını kullanır. Bu yüzden beklenen değer yalnızca $X$'in dağılımına bağlıdır: aynı dağılıma sahip iki rastgele değişkenin beklenen değeri aynıdır ya da ikisinin de beklenen değeri yoktur.

Neden 2'nin kuvvetleri ve neden aşağıdan? İncelen ızgaralarla aşağı yuvarlamanın başka herhangi bir yolu aynı limiti verir. Bu, bir sonraki teoremin ilk kısmıdır ve ispatı N6'nın ölçü teorisini gerektirir. İkinci kısım, yeni tanımın eski cevapları değiştirmediğini söyler ve onu şimdi ispatlıyoruz.

::: theorem thm:exp-general-agrees (Genel beklenen değer iki durumu genişletir)
1. $X \ge 0$ bir rastgele değişken olsun ve $Y_1 \le Y_2 \le \cdots$, her sonuçta $X$'e yakınsayan, sonlu sayıda değeri olan ve $Y_n \ge 0$ koşulunu sağlayan rastgele değişkenler olsun. O zaman $\mathbb{E}[Y_n] \to \mathbb{E}[X]$. (İspat N6'dadır.)
2. Kesikli bir rastgele değişken, ancak ve ancak @def:expectation-discrete anlamında bir beklenen değere sahipse integrallenebilirdir ve iki beklenen değer eşittir.
3. Yoğunluğu olan bir rastgele değişken, ancak ve ancak @def:expectation-density anlamında bir beklenen değere sahipse integrallenebilirdir ve iki beklenen değer eşittir.
:::

::: proof
Madde 2 ve madde 3'ü ispatlıyoruz. Her durumda önce $\mathbb{E}[X^+]$'nın pozitif değerler üzerindeki toplam ya da integral olduğunu gösteririz. Aynı ispat $-X$ için $\mathbb{E}[X^-]$'yı verir ve iddialar toplama ve çıkarmayla çıkar.

Madde 2. $X$'in değerleri $x \in S$, olasılık kütle fonksiyonu $p_X$ olsun. $\psi_n(X^+) = v$ değeri, $X$ değişkeni $\psi_n(x^+) = v$ koşulunu sağlayan $x$ değerlerinden birini aldığında ortaya çıkar. Sayılabilir toplamsallıktan ve negatif olmayan terimlerin toplamı herhangi bir biçimde gruplanabildiğinden şu eşitlik geçerlidir:
$$ \mathbb{E}[\psi_n(X^+)] = \sum_{x \in S} \psi_n(x^+) \, p_X(x) . $$
Her terim en çok $x^+ p_X(x)$'tir, bu yüzden $\mathbb{E}[\psi_n(X^+)] \le \sum_x x^+ p_X(x)$. Tersine, $E \subseteq S$ sonlu olsun. O zaman $\mathbb{E}[\psi_n(X^+)] \ge \sum_{x \in E} \psi_n(x^+) \, p_X(x)$ olur ve bu sonlu toplam $\sum_{x \in E} x^+ p_X(x)$'e yakınsar. Böylece her sonlu $E$ için, dolayısıyla $E$ üzerinden alınan supremum için de $\mathbb{E}[X^+] \ge \sum_{x \in E} x^+ p_X(x)$ olur. Yani $[0, \infty]$ içinde $\mathbb{E}[X^+] = \sum_{x \in S} x^+ p_X(x)$.

Madde 3. $X$'in yoğunluğu $f$ olsun. $v = k 2^{-n} < n$ için $\mathbb{P}(\psi_n(X^+) = v) = \int_v^{v + 2^{-n}} f$ olur; yalnızca $v = 0$ durumunda olay $\{X < 0\}$'ı da içerir. Ama orada değer $v = 0$'dır, bu yüzden bu kısım ortalamaya bir şey katmaz. Ayrıca $\mathbb{P}(\psi_n(X^+) = n) = \int_n^\infty f$. $\psi_n$ her parçada sabit olduğundan şu eşitlik geçerlidir:
$$ \mathbb{E}[\psi_n(X^+)] = \int_0^\infty \psi_n(x) f(x) \, dx . $$
$\psi_n(x) \le x$ eşitsizliğinden $\mathbb{E}[\psi_n(X^+)] \le \int_0^\infty x f(x) \, dx$ çıkar. $[0, n)$ üzerinde $\psi_n(x) > x - 2^{-n}$ eşitsizliğinden şu çıkar:
$$ \mathbb{E}[\psi_n(X^+)] \ge \int_0^n \psi_n(x) f(x) \, dx \ge \int_0^n x f(x) \, dx - 2^{-n} . $$
$n \to \infty$ iken sağ taraf, sonlu ya da sonsuz, $\int_0^\infty x f(x) \, dx$'e yaklaşır. Böylece $\mathbb{E}[X^+] = \int_0^\infty x f(x) \, dx$.
:::

::: lean thm:exp-general-agrees
:::

Bundan sonra $\mathbb{E}[X]$, @def:expectation-general tanımındaki beklenen değer anlamına gelir. $X$ kesikliyse onu bir toplamla, yoğunluğu varsa bir integralle hesaplarız. Bütün rastgele değişkenler için geçerli bir teoremde ispatı bu iki durumda veririz ve genel ispatın N6'yı beklediği yeri işaretleriz.

## Örnekler

::: example ex:exp-general-uniform (Çözümlü bir örnek: tanımdan düzgün dağılım)
$X$, $[0, 1]$ üzerinde düzgün dağılmış olsun. $n \ge 1$ için $n$'deki kesme uygulanmaz ve $X \in [k 2^{-n}, (k + 1) 2^{-n})$ olduğunda $\psi_n(X) = k 2^{-n}$ olur; bu olayın olasılığı $2^{-n}$'dir. Böylece şu bulunur:
$$ \mathbb{E}[\psi_n(X)] = \sum_{k=0}^{2^n - 1} k 2^{-n} \cdot 2^{-n} = 2^{-2n} \cdot \frac{(2^n - 1) 2^n}{2} = \frac{1 - 2^{-n}}{2} \to \frac12 . $$
Toplamlar, @thm:exp-general-agrees teoreminin söylediği gibi, $\frac12$'ye aşağıdan yaklaşır.
:::

::: example ex:exp-general-bus (Otobüs durağı)
Girişteki $W$ bekleme süresi için $\psi_n(W) = v$ olayı, otobüs oradaysa ve $v = 0$ ise ya da otobüs yoksa ve düzgün bekleme süresi aşağı yuvarlanınca $v$ oluyorsa gerçekleşir. Böylece $\mathbb{E}[\psi_n(W)] = \frac12 \cdot 0 + \frac12 \, \mathbb{E}[\psi_n(U)]$ olur; burada $U$, $[0, 10]$ üzerinde düzgün dağılmıştır. $n \to \infty$ iken bu değer $\frac12 \cdot 5 = 2.5$ dakikaya, yani doğal cevaba yakınsar.
:::

Örnek olmayan bir durum: @sec:exp-densities kısmındaki Cauchy dağılımına sahip bir $X$ rastgele değişkeni integrallenebilir değildir. @thm:exp-general-agrees teoreminin 3. maddesi $\mathbb{E}[X^+] = \mathbb{E}[X^-] = \infty$ verir. $\infty - \infty$ farkının bir anlamı yoktur ve $X$'in beklenen değeri yoktur.

::: pitfall pit:exp-integrable-both (İntegrallenebilirlik her iki kısmı da ister)
$X \ge 0$ için “integrallenebilir” ile “$\mathbb{E}[X] < \infty$” aynı anlama gelir. Her iki işaretten de değer alan bir değişken için, integrallerin bir limitinin sonlu olması yetmez: Cauchy dağılımının simetrik integralleri 0'a yakınsar. İntegrallenebilirlik, $\mathbb{E}[X^+] < \infty$ ve $\mathbb{E}[X^-] < \infty$ ister; bu da $\mathbb{E}[|X|] < \infty$ ile aynı şeydir.
:::

::: check chk:exp-general
1. $x = 1.7$ için $\psi_1(x)$, $\psi_2(x)$ ve $\psi_3(x)$ değerlerini hesaplayın.
2. Bir rastgele değişken için $\mathbb{E}[X^+] = 3$ ve $\mathbb{E}[X^-] = \infty$. İntegrallenebilir mi? Beklenen değeri var mı?
3. Bir $W$ bekleme süresi $\frac13$ olasılıkla 0'dır, aksi hâlde hızı 1 olan üstel dağılıma sahiptir. @ex:exp-general-bus örneğindeki gibi $\mathbb{E}[W]$ için bir tahmin yapın.
:::
