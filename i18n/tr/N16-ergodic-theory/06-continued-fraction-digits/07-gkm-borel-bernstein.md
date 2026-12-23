---
title: "Büyük basamaklar"
source: content/N16-ergodic-theory/06-continued-fraction-digits/07-gkm-borel-bernstein.md
source_hash: "f446271b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi$'nin ilk $430$ basamağının en büyüğü $436$'dır. Sonra $a_{431} = 20\,776$ gelir. Basamaklar bağımsız olsaydı, hangi $b_n$ sınırlarının sonsuz kez aşıldığını Borel ile Cantelli'nin iki lemması söylerdi. Bağımsız değildirler ve yardıma @eq:gkm-quasi gelmek zorundadır.

::: theorem thm:gkm-borel-bernstein (Borel ve Bernstein teoremi)
$b_1, b_2, \dots \ge 1$ gerçek sayılar olsun.

1. $\sum \frac{1}{b_n} < \infty$ ise hemen hemen her $x$ için $a_n(x) \ge b_n$ yalnızca sonlu sayıda $n$ için olur.
2. $\sum \frac{1}{b_n} = \infty$ ise hemen hemen her $x$ için $a_n(x) \ge b_n$ sonsuz çoklukta $n$ için olur.
:::

::: proof
$\{ x : a_1(x) \ge b \}$ kümesi, $1$ noktası olmadan $(0, \frac{1}{\lceil b \rceil}]$'dir ve $b \ge 1$ için $b \le \lceil b \rceil \le 2b$'dir. Demek ki uzunluğu $\frac{1}{2b}$ ile $\frac1b$ arasındadır. $I$, mertebesi $n - 1$ olan bir aralık olsun. $a_n(x) = a_1(G^{n-1}x)$'tir, dolayısıyla @eq:gkm-quasi şunu verir:
$$ \frac{1}{4 b_n} \, m(I) \le m(I \cap \{ a_n \ge b_n \}) \le \frac{2}{b_n} \, m(I) . $$ {#eq:gkm-large}
Bu, $n = 1$ için de geçerlidir.

1. Sağ yarıyı bütün $I$'lar üzerinden toplayın: $m \{ a_n \ge b_n \} \le \frac{2}{b_n}$. Şimdi Borel ile Cantelli'nin birinci lemmasını (@prop:mct-borel-cantelli) kullanın.
2. $M \le n$ için $A_n$, $M \le j \le n$ için $a_j < b_j$ olan $x \in X$ noktalarının kümesi olsun ve $A_{M-1} = X$ olsun. $A_{n-1}$ kümesi, rasyonel noktalar farkıyla, mertebesi $n - 1$ olan aralıkların bir birleşimidir. @eq:gkm-large eşitsizliğinin sol yarısı gereğince
$$ m(A_n) \le \Big( 1 - \frac{1}{4 b_n} \Big) m(A_{n-1}) \le \exp \Big( - \sum_{j=M}^n \frac{1}{4 b_j} \Big) \to 0 . $$
Demek ki her $M$ için, hemen hemen her $x$'in $a_n \ge b_n$ olan bir $n \ge M$'si vardır. Sıfır ölçülü kümelerin $M$ üzerinden birleşimini alın.
:::

Örneğin $n \ge 3$ için $b_n = n \log n$ ya da $b_n = n (\log n)^2$ alın. Hemen hemen her $x$ için $a_n \ge n \log n$ sonsuz kez, $a_n \ge n (\log n)^2$ ise yalnızca sonlu kez olur. İlk $n$ basamağın en büyüğü $n$ büyüklüğündedir: $\frac{n}{\log 2}$'ye bölünürse bir limit dağılımı vardır (@exr:gkm-largest). $n = 431$ için bu birim $622$'dir, dolayısıyla $20\,776$ bunun $33$ katıdır. Yasa, böyle ya da daha büyük bir değere $0.03$ olasılığını verir (@fig:gkm-large).

::: figure fig:gkm-large {fig=n16-gkm-large width=0.75}
$\pi$'nin ilk $n$ basamağının en büyüğü, iki logaritmik ölçekte, $\frac{n}{\log 2}$ doğrusuyla birlikte. Sıçramalar $n = 2$, $4$, $307$ ve $431$'dedir.
:::

## Kesirlerle yaklaşım

@eq:gkm-error gereğince $x \in X$'in her yakınsayanı $\lvert x - \frac{p_n}{q_n} \rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{q_n^2}$ eşitsizliğini sağlar ve büyük bir basamak daha küçük bir hata verir. Demek ki @thm:gkm-borel-bernstein bize $n$'nin yerine $q_n$ ölçeğiyle gerekir ve çeviriyi @thm:gkm-levy yapar. Sonuç, **yaklaşım üzerine Khinchin teoremi**dir (Khinchin's theorem on approximation).

::: theorem thm:gkm-khinchin-approx (Yaklaşım üzerine Khinchin teoremi)
$\psi(1), \psi(2), \dots$ pozitif sayılar olsun ve şu eşitsizliği ele alalım:
$$ \Big\lvert x - \frac pq \Big\rvert < \frac{\psi(q)}{q} . $$ {#eq:gkm-approx}

1. $\sum \psi(q) < \infty$ ise hemen hemen her gerçek $x$ için @eq:gkm-approx eşitsizliğini yalnızca sonlu sayıda $(p, q)$ ikilisi sağlar.
2. $\sum \psi(q) = \infty$ ise ve $q \psi(q)$ artmıyorsa hemen hemen her gerçek $x$ için @eq:gkm-approx eşitsizliğini sonsuz çoklukta $\frac pq$ kesri sağlar.
:::

::: proof
$x$'i bir tam sayı kadar kaydırmak yalnızca $p$'yi değiştirir. Demek ki $x \in (0, 1)$ olsun.

1. $E_q$, bir $p$'nin @eq:gkm-approx eşitsizliğini sağladığı $x \in (0, 1)$ sayılarının kümesi olsun. O zaman $qx$'e uzaklığı en küçük olan $p$ tam sayısı da onu sağlar ve $0 \le p \le q$'dur. Demek ki $m(E_q) \le (q + 1) \frac{2 \psi(q)}{q} \le 4 \psi(q)$'dur. @prop:mct-borel-cantelli gereğince hemen hemen her $x$ yalnızca sonlu sayıda $E_q$'dadır. Her $q$ için yalnızca sonlu sayıda $p$ olanaklıdır.
2. $\phi(q) = q \psi(q)$ olsun; bu artmaz. O zaman $\psi(q)$ da artmaz. Demek ki yoğunlaştırma testi (@prop:ser-condensation) $\sum_j \phi(2^j) = \sum_j 2^j \psi(2^j) = \infty$ verir. $\phi(2^{2n}) + \phi(2^{2n+1}) \le 2 \phi(4^n)$ olduğundan $\sum_n \phi(4^n) = \infty$ da olur. $b_{n+1} = \max(1, 1 / \phi(4^n))$ olsun. O zaman $\sum \frac{1}{b_{n+1}} = \sum \min(1, \phi(4^n)) = \infty$'dur. @thm:gkm-borel-bernstein gereğince hemen hemen her $x$ için $a_{n+1} \ge b_{n+1}$ sonsuz çoklukta $n$ için olur. $\frac{\pi^2}{12 \log 2} < \log 4$ olduğundan, @thm:gkm-levy gereğince böyle bir $x$ için bütün büyük $n$'lerde $q_n \le 4^n$ de olur. Böyle $x$ ve $n$ için $a_{n+1} \ge \frac{1}{\phi(4^n)} \ge \frac{1}{\phi(q_n)}$ elde ederiz ve @eq:gkm-error şunu verir:
$$ \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{a_{n+1} q_n^2} \le \frac{\phi(q_n)}{q_n^2} = \frac{\psi(q_n)}{q_n} . $$
Yakınsayanlar farklı kesirlerdir, dolayısıyla bunlardan sonsuz çoklukta vardır.
:::

$q \ge 2$ için $\psi(q) = \frac{1}{q \log q}$ ile seri ıraksar, $\frac{1}{q (\log q)^2}$ ile yakınsar.

Bütün $q$'lar için $q \psi(q) \le \frac12$ ise @eq:gkm-approx eşitsizliğinin bütün çözümleri yakınsayandır. Bu, Kısım 6.8'in de gerek duyduğu bir sonraki lemmadır.

::: lemma lem:gkm-legendre (Legendre ölçütü)
$x \in X$ olsun ve $p$ ile $q \ge 1$, $\lvert x - \frac pq \rvert < \frac{1}{2 q^2}$ olan tam sayılar olsun. O zaman $\frac pq$, $x$'in bir yakınsayanıdır.
:::

::: proof
$\frac pq$'nun bir yakınsayan olmadığını varsayalım. $q_0 = 1$ ve $q_n \to \infty$ olduğundan $q_n \le q < q_{n+1}$ olan bir $n \ge 0$ vardır. @prop:gkm-convergents içindeki determinant $\pm 1$'dir, dolayısıyla $p = u p_n + v p_{n+1}$ ve $q = u q_n + v q_{n+1}$ olan $u$, $v$ tam sayıları vardır.

$\frac pq \ne \frac{p_n}{q_n}$ olduğundan $v \ne 0$'dır. $u = 0$ olsaydı ya da $u$ ile $v$'nin işareti aynı olsaydı $q \ge q_{n+1}$ olurdu. Demek ki $u$ ile $v$'nin işaretleri terstir, $q_n x - p_n$ ile $q_{n+1} x - p_{n+1}$'inkiler de terstir. Demek ki $qx - p = u (q_n x - p_n) + v (q_{n+1} x - p_{n+1})$ ifadesinde iki terimin işareti aynıdır ve
$$ \lvert q_n x - p_n \rvert \le \lvert q x - p \rvert < \frac{1}{2q} . $$
$p q_n - p_n q$ tam sayısı $0$ değildir. Demek ki $\frac{1}{q q_n} \le \lvert \frac pq - \frac{p_n}{q_n} \rvert < \frac{1}{2 q^2} + \frac{1}{2 q q_n}$'dir. Bu, $q < q_n$ verir; bu bir çelişkidir.
:::

::: check chk:gkm-borel-bernstein
1. Hemen hemen her $x$ için $a_n \ge n^2$ sonsuz kez olur mu? Peki ya $a_n \ge 10^6$?
2. Rastgele bir $x$ için $a_{10} \ge 100$ olma olasılığına @eq:gkm-large ile sınırlar verin.
3. Hangi $s > 0$ değerleri için hemen hemen her $x$'in $\lvert x - \frac pq \rvert < q^{-s}$ olan sonsuz çoklukta kesri vardır?
:::
