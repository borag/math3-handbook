---
title: Birim kökler
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/01-unity-equation.md
source_hash: "3eba03bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z^2 = 1$ denkleminin iki çözümü vardır: $1$ ve $-1$. $z^4 = 1$ denkleminin dört çözümü vardır: $1$, $i$, $-1$ ve $-i$. Örneğin $i^4 = (i^2)^2 = (-1)^2 = 1$. $z^n = 1$ denkleminin kaç çözümü vardır ve bunlar düzlemde neredeler?

## Kutupsal biçimle çözmek

$0^n = 0$ olduğu için bir çözüm $0$ değildir. Bu yüzden onu [[polar-form|kutupsal biçimde]] yazabiliriz: $r > 0$ olmak üzere $z = r(\cos\theta + i\sin\theta)$. [[de-moivre-formula|De Moivre formülüne]] göre şu eşitlik vardır:
$$ z^n = r^n(\cos n\theta + i\sin n\theta). $$
$1$ sayısının modülü $1$, argümanı $0$'dır. Kutupsal biçimde yazılmış iki sayı, ancak ve ancak modülleri aynıysa ve açıları $2\pi$'nin tam sayı katı kadar farklıysa eşittir (Bölüm 8). Bu yüzden ancak ve ancak şu koşullar sağlanırsa $z^n = 1$ olur:
$$ r^n = 1 \quad\text{ve}\quad n\theta = 2\pi k \text{ olacak biçimde bir tam sayı: } k. $$
$r$ modülü pozitif bir gerçek sayıdır ve $r^n = 1$ olan tek pozitif gerçek sayı $r = 1$'dir. Açı ise $\theta = \frac{2\pi k}{n}$'dir.

Demek ki bütün çözümler birim çember üzerinde, $0, \frac{2\pi}{n}, \frac{4\pi}{n}, \dots$ açılarındadır. $k$'nin bir değerinden sonrakine geçerken açı $\frac{2\pi}{n}$ kadar artar. $k = n$ için açı $2\pi$ olur ve $k = 0$'ın $1$ noktasına döneriz. Böylece $k = 0, 1, \dots, n - 1$ değerleri bütün çözümleri verir. Bunlar $n$ farklı nokta verir, çünkü açıları $[0, 2\pi)$ aralığındadır ve hepsi farklıdır.

::: definition def:uni-root-of-unity (Birim kök)
$n \ge 1$ bir doğal sayı olsun. $z^n = 1$ olan bir $z$ karmaşık sayısına $n$. dereceden **birim kök** denir.
:::

::: lean def:uni-root-of-unity
:::

İngilizcedeki “unity” sözcüğü, bir sayısı için kullanılan eski bir sözcüktür. $n$. dereceden birim köklerden $1$'den sonra gelen ilkinin kendine ait bir harfi vardır:
$$ \omega = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}. $$ {#eq:uni-omega}
De Moivre formülüne göre $\omega$'nın kuvvetleri $\omega^k = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}$'dir. Bunlar, bulduğumuz çözümlerin ta kendisidir. $\omega$ ile her çarpma, düzlemi $0$ etrafında $\frac{2\pi}{n}$ açısı kadar döndürür (@fig:unity-powers).

::: figure fig:unity-powers {fig=s23-unity-powers width=0.55}
Sekizinci dereceden birim kökler, $\omega = \cos\frac{2\pi}{8} + i\sin\frac{2\pi}{8}$ sayısının kuvvetleridir. $\omega$ ile her çarpma $\frac{2\pi}{8} = 45^\circ$ döndürür ve sekiz dönüşten sonra $\omega^8 = 1$ olur.
:::

::: theorem thm:uni-roots-of-unity (n. dereceden birim kökler)
$n \ge 1$ bir doğal sayı olsun ve $\omega$ sayısı @eq:uni-omega eşitliğindeki gibi olsun. $z^n = 1$ denkleminin tam $n$ tane çözümü vardır:
$$ \omega^k = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}, \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-roots}
Bunlar birim çember üzerindedir. $n \ge 3$ için bunlar, bir köşesi $1$'de olan, $n$ kenarlı düzgün bir çokgenin köşeleridir.
:::

::: proof
Tanımdan önceki hesap, ancak ve ancak bir $k$ tam sayısı için $z = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}$ ise $z^n = 1$ olduğunu gösterir. Ayrıca $k = 0, 1, \dots, n - 1$ değerlerinin $n$ farklı sayı verdiğini ve hepsini kapsadığını gösterir. De Moivre formülüne göre bu sayılar $\omega^k$ sayılarıdır.

Çokgen için: $\omega$ ile çarpma düzlemi $0$ etrafında $\frac{2\pi}{n}$ kadar döndürür (Bölüm 8). Her $k$ için $\omega^k$'yı $\omega^{k + 1}$'e, $\omega^{n - 1}$'i de $\omega^n = 1$'e götürür. Böylece $1, \omega, \dots, \omega^{n - 1}$ çokgeninin her kenarını sonraki kenara, her açısını da sonraki açıya götürür. Dönme uzunlukları ve açıları korur. Bu yüzden bütün kenarlar eşittir, bütün açılar eşittir ve çokgen düzgündür (@fig:unity-polygons).
:::

::: lean thm:uni-roots-of-unity
:::

::: figure fig:unity-polygons {fig=s23-unity-polygons width=1.0}
$n = 3, 4, 5, 6$ için $n$. dereceden birim kökler. Her resimde bunlar, birim çembere çizilmiş, bir köşesi $1$'de olan düzgün bir çokgenin köşeleridir ve sonraki köşe $\omega$'dır.
:::

Bölüm 9'daki üstel biçimde $\omega = e^{2\pi i/n}$ ve $\omega^k = e^{2\pi i k/n}$'dir. İki biçim de aynı şeyi söyler: modül $1$, açı $\frac{2\pi k}{n}$.

::: example ex:uni-cube
$n = 3$ için @eq:uni-roots şunu verir:
$$ 1, \qquad \omega = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3} = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i, \qquad \omega^2 = -\frac{1}{2} - \frac{\sqrt{3}}{2}\,i. $$
Bunu açılar olmadan kontrol edebiliriz. $z^3 - 1 = (z - 1)(z^2 + z + 1)$ olduğundan çözümler $1$ ve $z^2 + z + 1 = 0$ denkleminin kökleridir. Diskriminant $-3$'tür ve $i\sqrt{3}$ onun bir karekökü olur. Böylece kök formülü $z = \frac{-1 \pm i\sqrt{3}}{2}$ verir, yani aynı iki sayıyı. Bunlar, @fig:unity-polygons içindeki ilk resimde olduğu gibi, bir eşkenar üçgenin köşeleridir.
:::

::: example ex:uni-sixth
$n = 6$ için $\omega = \cos 60^\circ + i\sin 60^\circ = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$. Altıncı dereceden altı birim kök şunlardır:
$$ \pm 1, \qquad \pm\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right), \qquad \pm\left(\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right). $$
Burada $\omega^3 = \cos 180^\circ + i\sin 180^\circ = -1$ ve $\omega^{k + 3} = -\omega^k$'dir. Altı nokta, @fig:unity-opening içindeki altıgenin köşeleridir.
:::

## Kuvvetler ve eşlenikler

$\omega$'nın kuvvetleri tekrarlanır: $\omega^n = 1$ olduğundan $\omega^{k + n} = \omega^k\,\omega^n = \omega^k$. Yani $\omega^k$ yalnızca $k$'nin $n$'ye bölümünden kalana bağlıdır. $n = 6$ için $\omega^{20} = \omega^{18}\,\omega^2 = \omega^2$, çünkü $18 = 3 \cdot 6$.

::: proposition prop:uni-powers (Birim kökler için kurallar)
$n \ge 1$ olsun ve $\omega$ sayısı @eq:uni-omega eşitliğindeki gibi olsun.

1. Ancak ve ancak $n$, $j$'yi bölüyorsa $\omega^j = 1$ olur.
2. $n$. dereceden iki birim kökün çarpımı da $n$. dereceden bir birim köktür.
3. $n$. dereceden her $z$ birim kökü için $\frac{1}{z} = \overline{z}$ olur ve bu sayı da $n$. dereceden bir birim köktür. Özel olarak $\overline{\omega^k} = \omega^{n - k}$.
:::

::: proof
1. @eq:uni-roots gereğince $\omega^j = \cos\frac{2\pi j}{n} + i\sin\frac{2\pi j}{n}$ olur. Bu sayı ancak ve ancak $\frac{2\pi j}{n}$, $2\pi$'nin tam sayı katıysa, yani $\frac{j}{n}$ tam sayıysa $1$ olur.

2. $z^n = 1$ ve $w^n = 1$ ise $(zw)^n = z^n w^n = 1$.

3. Bir birim kökün modülü $1$'dir, bu yüzden $z\overline{z} = |z|^2 = 1$ ve $\frac{1}{z} = \overline{z}$. Ayrıca $\overline{z}^{\,n} = \overline{z^n} = \overline{1} = 1$. Son olarak $\omega^k\,\omega^{n - k} = \omega^n = 1$, bu yüzden $\omega^{n - k} = \frac{1}{\omega^k} = \overline{\omega^k}$.
:::

::: lean prop:uni-powers
:::

Madde 3, $n$. dereceden birim köklerin eşlenik çiftler hâlinde, yani gerçek eksene göre ayna görüntüleri olarak geldiğini söyler. Kendi eşleniği olan bir birim kök gerçektir. Gerçek olanlar $1$ ve $n$ çiftse $-1$'dir.

::: pitfall pit:uni-real-root (İki tarafın gerçek bir kökünü almayın)
$z^4 = 1$ eşitliğinden $z = 1$ ya da $z = -1$ sonucu çıkmaz. Bunlar yalnızca gerçek çözümlerdir. “İki tarafın dördüncü kökünü alın” kuralı gerçek sayılardan gelir, orada $x^4 = 1$ denkleminin iki çözümü vardır. Karmaşık sayılarda $z^4 = 1$ denkleminin dört çözümü vardır ve bu kuralla $i$ ile $-i$ kaybolur.
:::

::: pitfall pit:uni-count (Kökleri bir kez sayın)
$k = 0, 1, \dots, n$ için $\frac{2\pi k}{n}$ açıları $n + 1$ değerdir, ama $k = n$, $k = 0$ ile aynı noktayı verir. Kök sayısı $n$'dir, $n + 1$ değil. Bir çizim yardımcı olur: çokgenin $n$ köşesi vardır.
:::

::: check chk:uni-roots
1. Sekizinci dereceden birim kökleri $a + bi$ biçiminde yazın.
2. $n = 5$ için $\omega^{12}$, $\omega^{-1}$ ve $\overline{\omega^2}$ sayılarını $0 \le k \le 4$ olacak şekilde $\omega^k$ olarak yazın.
3. $-i$ altıncı dereceden bir birim kök müdür? On ikinci dereceden bir birim kök müdür?
:::
