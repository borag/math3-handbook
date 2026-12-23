---
title: "Genel operatörler için maksimum ilkeleri"
source: content/N11-elliptic-equations/05-maximum-principles/index.md
source_hash: "e9e671b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Isıtıcısı olmayan bir odada en sıcak yer bir duvardadır. Bu, $-\Delta u = 0$ için maksimum ilkesidir. Şimdi odadaki bir malzeme ısı üretsin, daha sıcak olduğu yerde de daha çok ısı üretsin: uçları soğuk bir $(0, 1)$ çubuğu üzerinde $-u'' = \mu u + 1$. Küçük $\mu$ için sıcaklık içeride pozitiftir. $\mu = 12$ için denklemin hâlâ bir çözümü vardır, ama her noktada ısı üretildiği hâlde çözüm her yerde negatiftir. $\mu = 8$ ile $\mu = 12$ arasında ne kayboldu?

::: figure fig:emx-opening {fig=n11-emx-opening width=0.95}
$(0, 1)$ üzerinde, $u(0) = u(1) = 0$ ile $-u'' - \mu u = 1$'in çözümü. $\mu > 0$ için $u = \frac1\mu \big( \cos(\sqrt\mu \, (x - \frac12)) / \cos \frac{\sqrt\mu}2 - 1 \big)$'dir. (a) $\mu = 0$ ve $\mu = 8$: pozitif, ortadaki değerler $0.125$ ve $0.677$. (b) $\mu = 12$: negatif, ortadaki değer $-0.602$. Arada, $\mu = \pi^2$'de, çözüm yoktur.
:::

Bir maksimum ilkesi, bir çözümü, çözüm için bir formül olmadan, sınır değerleriyle sınırlar. Onu değişken katsayılı, bir sürüklenme terimi ve bir $cu$ terimi olan operatörler için ispatlarız. Belirleyici olan $c$'nin işaretidir. Sonra onu teklik için, $u$ ve $\nabla u$'nun sınırları için, simetri için ve doğrusal olmayan denklemlerin çözümlerinin varlığı için kullanırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- zayıf ve güçlü maksimum ilkesini ispatlamak ve $c$'nin işaretinin her adımda ne yaptığını söylemek;
- bir çözümü, kendi kurduğunuz bir karşılaştırma fonksiyonuyla, gradyanını da Bernstein yöntemiyle sınırlamak;
- ilkeyi $c < 0$ için dar bölgelerde, küçük bölgelerde ve pozitif bir üst çözümün var olduğu yerde kurtarmak;
- sınırlı bir sürüklenme terimiyle zayıf çözümlerin tekliğini ispatlamak;
- hareketli düzlemlerle, bir yuvardaki pozitif çözümlerin radyal olduğunu ispatlamak;
- doğrusal olmayan bir denklemi bir alt çözüm ile bir üst çözüm arasında, kâğıt üzerinde ve bir ızgarada çözmek.

## Ön koşullar

N9'dan: Laplace operatörü için maksimum ilkesi ve Hopf lemması (@thm:plp-strong-maximum, @thm:plp-hopf), Newton potansiyeli (@thm:pgn-newtonian) ve birinci özfonksiyon (@prop:psv-first). Bölüm 1-3'ten: kesme (@lem:esb-truncation, @prop:esb-zero-rules), @thm:esm-sobolev eşitsizliği, zayıf çözümler (@def:ewk-weak-solution) ve Fredholm alternatifi (@thm:ewk-fredholm). @sec:emx-strong ve @sec:emx-negative kısımlarını atlayan bir okurun onlardan yalnızca @cor:emx-positive sonucuna, ispatıyla birlikte @lem:emx-volume lemmasına ve ardından gelen açıklamayla birlikte @prop:emx-small-volume önermesine ihtiyacı vardır. Son ikisi yalnızca Bölüm 1-3'ü kullanır.

$U$, $\mathbb{R}^n$'nin boştan farklı bir açık alt kümesidir ve $V \Subset U$, $\bar V$'nin $U$'nun kompakt bir alt kümesi olduğu anlamına gelir. $L^2(U)$'nun normu $\lVert \cdot \rVert$'dir ve $|E|$, bir $E$ kümesinin ölçüsüdür. $u_+ = \max(u, 0)$ ve $u_- = \max(-u, 0)$ yazarız, dolayısıyla $u = u_+ - u_-$'dir. Sınırlı bir $b$ sürüklenmesi için $|b|$'nin $U$'daki supremumunu $\lVert b \rVert_\infty$ ile gösteririz. $a_0$ ve $a_1$ sayıları @eq:ewk-elliptic koşulundaki eliptiklik sınırlarıdır ve $\lambda_1$, $-\Delta$'nın $U$'daki birinci Dirichlet özdeğeridir.
