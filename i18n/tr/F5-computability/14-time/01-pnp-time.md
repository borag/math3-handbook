---
title: Adımları saymak
source: content/F5-computability/14-time/01-pnp-time.md
source_hash: "5a4b202c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çalışmanın süresi, adım sayısıdır (@def:turm-configuration). Bu süre, girdinin uzunluğunun bir fonksiyonu olarak ölçülür.

::: definition def:pnp-time (Süre)
1. $M$, bir şerit ya da birkaç şeritle (@def:turm-machine, @def:turm-multitape) çalışan ve girdi alfabesi $\Sigma$ üzerindeki her kelimede duran bir Turing makinesi olsun. $M$'nin $w$ üzerindeki süresi $t_M(w)$, $M$'nin $w$ üzerindeki çalışmasının adım sayısıdır. $M$'nin **zaman karmaşıklığı** (time complexity) şu fonksiyondur:
$$ t_M(n) = \max \{ t_M(w) : w \in \Sigma^*, \ |w| = n \} . $$
2. Aritmetikli bir yazmaç programı, @def:rgm-program içindeki komutlara ek olarak dört komut daha içerir: $\mathrm{add}(i, j, k)$ komutu $R_i$'yi $R_j + R_k$ yapar; $\mathrm{sub}(i, j, k)$ onu $R_j \mathbin{\dot -} R_k$, $\mathrm{half}(i, j)$ onu $\lfloor R_j / 2 \rfloor$, $\mathrm{mul}(i, j, k)$ ise onu $R_j R_k$ yapar. Bir çalışmanın *birim maliyeti*, $\mathrm{halt}$ dışında yürüttüğü komutların sayısıdır. Çalışmanın *logaritmik maliyeti* ise bu komutların her birine $1$ ile her yazmaç argümanının ikili uzunluğu $\ell(R)$'nin toplamını yükler. Uzunluklar tekrarlarıyla birlikte ve komuttan önceki değerlerle sayılır. Burada $\ell(0) = 0$ ve $x \ge 1$ için $\ell(x) = \lfloor \log_2 x \rfloor + 1$ olur.
:::

::: lean def:pnp-time
:::

Zaman karmaşıklığı en kötü durumdur. @prop:turm-binary-successor içindeki Succ makinesi, ikili bir sayıya $1$ ekler. $1^n$ dışındaki uzunluğu $n$ olan her kelimede $2n + 2$ adım, $1^n$ üzerinde ise $n = 0$ için de $2n + 3$ adım atar. Bu yüzden $t_{\mathrm{Succ}}(n) = 2n + 3$ olur. @prop:turm-palindromes içindeki Pal makinesi, uzunluğu $n$ olan her palindromda $(n + 1)(n + 2)/2 + 1$ adım atar, diğer kelimelerde ise daha az adım atar. Dolayısıyla $t_{\mathrm{Pal}}(n)$ bu değerdir. `TestWorst`, ikisini de $n \le 10$ için kontrol eder.

Bir $x$ sayısının uzunluğu birli gösterimde $x$, ikili gösterimde $\ell(x)$'tir. Bu yüzden @sec:rgm-computable içindeki çarpma programının $7xy$ adımı, ikili gösterimde üsteldir. Bundan sonra sayılar ikili gösterimdedir.

::: algorithm alg:pnp-steps (Adımları saymak)
Girdi: bir Turing makinesi $M$ ve bir uzunluk $n$.

1. $\{ 0, 1 \}$ üzerindeki uzunluğu $n$ olan her $w$ kelimesi için: $M$'yi $w$ üzerinde çalıştırın ve adımlarını sayın.
2. En büyük sayıyı döndürün. Bu sayı $t_M(n)$'dir.
:::

@fig:pnp-steps içindeki resim, palindromlar için üç makineyi $0^n$ üzerinde, $n \le 64$ için çizer. Pal tek şeritlidir, @sec:turm-variants içindeki Pal2 iki şeritlidir ve $3n + 4$ adım atar. Üçüncü makine Pal2'yi tek şeritte simüle eder (@thm:turm-multitape).

::: figure fig:pnp-steps {fig=f5-pnp-steps width=1.0}
Palindromlar için üç makinenin $0^n$ üzerindeki adımları, $n = 1, 2, 4, \dots, 64$ için, logaritmik eksenlerde ve kesikli $n$ ile $n^2$ doğrularıyla birlikte. İki şeritli Pal2, eğimi $1$ olan bir doğruyu izler. Pal ve Pal2'nin tek şeritli simülasyonu, eğimi $2$ olan doğruları izler.
:::

::: check chk:pnp-time
1. $t_{\mathrm{Pal}}(4)$ kaçtır ve uzunluğu $4$ olan hangi kelimeler bu değere ulaşır?
2. Bir makine, $x$'in ikili yazılışında $x + 1$ adım atıyor. Bu makinenin zaman karmaşıklığı, girdinin uzunluğu $n$'nin bir fonksiyonu olarak nedir?
3. $R_1 = 12$ iken $\mathrm{mul}(1, 1, 1)$ komutunun logaritmik maliyeti kaçtır?
:::
