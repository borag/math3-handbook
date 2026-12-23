---
title: "Rüzgârda bir bulut"
source: content/N9-partial-differential-equations/02-transport-characteristics/01-pfo-opening.md
source_hash: "4dc60f68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En basit taşıma denkleminin hız vektörü sabit bir $b \in \mathbb{R}^n$'dir:
$$ u_t + b \cdot \nabla u = 0 , \qquad x \in \mathbb{R}^n , \; t > 0 . $$ {#eq:pfo-constant}

::: definition def:pfo-transport (Taşıma denklemi)
$b$, $\mathbb{R}^n$ üzerinde bir vektör alanı olsun. Bir $u(x, t)$ fonksiyonu için $u_t + b(x) \cdot \nabla u = 0$ denklemine, $b$ hız alanıyla **taşıma denklemi** (transport equation) denir.
:::

::: lean def:pfo-transport
:::

@sec:pcl-models, @eq:pfo-constant denklemini bir denge yasasından türetir. Denklemin söylediği şudur. @eq:pfo-constant denkleminin sol tarafı, $u$'nun $\mathbb{R}^{n+1}$'in $(b, 1)$ yönündeki [[directional-derivative|yönlü türevidir]] (@prop:directional-from-gradient). Demek ki denklem, $u$'nun bu yöndeki doğrular boyunca değişmediğini söyler. $\xi$'den başlayan ve $b$ hız vektörüyle hareket eden bir gözlemci $t$ anında $\xi + bt$'dedir ve her zaman $u(\xi, 0)$ değerini okur.

::: proposition prop:pfo-constant (Sabit hız vektörü)
$b \in \mathbb{R}^n$ ve $g \in C^1(\mathbb{R}^n)$ olsun. O zaman @eq:pfo-constant denkleminin, $\mathbb{R}^n \times [0, \infty)$ üzerinde $C^1$ sınıfından ve $u(x, 0) = g(x)$ olan tek bir $u$ çözümü vardır; bu çözüm şudur:
$$ u(x, t) = g(x - bt) . $$ {#eq:pfo-shift}
:::

::: proof
$u$ bir çözüm olsun ve $\xi \in \mathbb{R}^n$ sabit olsun. Zincir kuralı gereğince şu elde edilir:
$$ \frac{d}{dt} u(\xi + bt, t) = b \cdot \nabla u(\xi + bt, t) + u_t(\xi + bt, t) = 0 . $$
Demek ki her $t \ge 0$ için $u(\xi + bt, t) = u(\xi, 0) = g(\xi)$ olur. $\xi = x - bt$ ile bu, @eq:pfo-shift eşitliğidir. Tersine, $u(x, t) = g(x - bt)$ olsun. O zaman $u$, $C^1$ sınıfındandır, $u(x, 0) = g(x)$, $\nabla u = \nabla g(x - bt)$ ve $u_t = -b \cdot \nabla g(x - bt)$'dir, dolayısıyla @eq:pfo-constant sağlanır.
:::

::: lean prop:pfo-constant
:::

Birinci mertebeden bir adi diferansiyel denklemin çözümünde bir serbest sabit vardır. Burada çözümde serbest bir $g$ fonksiyonu, yani her doğru için bir sabit vardır.

## Sönüm ve bir kaynak

Duman yere de çöker ve yol boyunca yeni duman gelebilir. Birim zamanda bir $cu$ parçası kaybolsun ve $f(x, t)$ gelen miktar olsun. O zaman şu elde edilir:
$$ u_t + b \cdot \nabla u + cu = f(x, t) . $$ {#eq:pfo-source}
$x = \xi + bt$ doğrusu boyunca $z(t) = u(\xi + bt, t)$ fonksiyonu $z' = -cz + f(\xi + bt, t)$ doğrusal denklemini sağlar. Çözümü şudur:
$$ z(t) = e^{-ct} g(\xi) + \int_0^t e^{-c(t - s)} f(\xi + bs, s) \, ds . $$

::: proposition prop:pfo-source (Kaynak ve sönüm) {lean="none: Mathlib has no uniqueness for the transport equation with a source along the lines x + bt, and no differentiation of the parameter integral with the moving argument"}
$b \in \mathbb{R}^n$, $c \in \mathbb{R}$ ve $g \in C^1(\mathbb{R}^n)$ olsun. $f$, $\mathbb{R}^n \times [0, \infty)$ üzerinde sürekli olsun ve orada sürekli olan $\partial f/\partial x_i$ türevleri bulunsun. O zaman @eq:pfo-source denkleminin, $\mathbb{R}^n \times [0, \infty)$ üzerinde $C^1$ sınıfından ve $u(x, 0) = g(x)$ olan tek bir çözümü vardır:
$$ u(x, t) = e^{-ct} g(x - bt) + \int_0^t e^{-c(t - s)} f\big( x - b(t - s), s \big) \, ds . $$ {#eq:pfo-source-solution}
:::

::: proof
Yukarıdaki hesap, bir çözümün bu biçimde olmak zorunda olduğunu gösterir: $\xi = x - bt$ koyun. Demek ki en çok bir çözüm vardır. @eq:pfo-source-solution fonksiyonunun $C^1$ sınıfından olduğu ve denklemi çözdüğü, integralin türevini aldığımız @exr:pfo-source alıştırmasıdır.
:::

İntegrali, dumanın geldiği $s$ zamanları üzerinden bir toplam olarak okuyun. $t$ anında $x$'te olan duman, $s$ anında $x - b(t - s)$'deydi. $e^{-c(t - s)}$ çarpanı, henüz çökmemiş olan orandır.

::: example ex:pfo-chimney (Bir baca)
$n = 1$, $b > 0$, $c > 0$ ve $g = 0$ olsun; $f(x, t) = q(x)$, $C^1$ sınıfından ve $[-1, 0]$ dışında sıfır olan $q \ge 0$ ile durağan bir kaynak olsun. @eq:pfo-source-solution içinde $y = x - b(t - s)$ değişken değiştirmesi şunu verir:
$$ u(x, t) = \frac{1}{b} \int_{x - bt}^{x} e^{-c(x - y)/b} q(y) \, dy . $$
$x \ge 0$ için, $x - bt \ge 0$ olduğu sürece değer $0$'dır, çünkü ilk duman henüz gelmemiştir. $x - bt \le -1$ olduğunda değer artık $t$'ye bağlı değildir ve $u(x) = u(0) e^{-cx/b}$'dir. Cephenin arkasında derişim, birim uzunluk başına $e^{-c/b}$ çarpanıyla azalır. Güçlü bir rüzgâr dumanı daha uzağa taşır ve onu $\frac1b$ çarpanıyla seyreltir.
:::

::: pitfall pit:pfo-sign (Kaydırmanın işareti)
$g(x - bt)$'nin grafiği, $g$'nin grafiğinin $+bt$ kadar kaydırılmış hâlidir. $b > 0$ için $u_t + bu_x = 0$'ın çözümü sağa ilerler. Bunu tepede deneyin: $g$ maksimumunu $0$'da alıyorsa, $g(x - bt)$ maksimumunu $x = bt$'de alır.
:::

::: check chk:pfo-opening
1. $u_t - 2u_x = 0$'ı $u(x, 0) = \sin x$ ile çözün. Dalga hangi yöne ilerler?
2. $u_t + 3u_x + u = 0$'ı $u(x, 0) = x^2$ ile çözün ve cevabınızı denklemde kontrol edin.
3. @ex:pfo-chimney örneğinde istasyon $x = 6$'da dursun ve $b = 2$ olsun. İstasyon dumanı ilk ne zaman ölçer ve okuduğu değer hangi andan itibaren sabittir?
:::
