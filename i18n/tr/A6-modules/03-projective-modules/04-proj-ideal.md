---
title: Projektif olan ama serbest olmayan bir ideal
source: content/A6-modules/03-projective-modules/04-proj-ideal.md
source_hash: "34f5d522"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İdeal

$R = \mathbb{Z}[\sqrt{-5}]$ ve $I = (2, 1 + \sqrt{-5})$ olsun. $I$'nın bir elemanı olan $2u + (1 + \sqrt{-5})v$, $a \equiv b \pmod 2$ koşulunu sağlayan bir $a + b\sqrt{-5}$ biçimindedir. Böyle her eleman da $I$'dadır, çünkü $a - b$ çift olmak üzere $a + b\sqrt{-5} = b(1 + \sqrt{-5}) + (a - b)$ yazılır. Yani şu eşitlik geçerlidir:
$$ I = \{ a + b\sqrt{-5} : a \equiv b \pmod 2 \} . $$ {#eq:proj-ideal}
@sec:ufd-failure içinde $I$'nın esas olmadığı ispatlandı. Bir üretecin normu (@def:idom-norm) $N(2) = 4$ ve $N(1 + \sqrt{-5}) = 6$ değerlerini bölerdi, bu yüzden normu $1$ ya da $2$ olurdu. Hiçbir elemanın normu $a^2 + 5b^2 = 2$ değildir. Normu $1$ olan bir eleman ise tersinirdir, oysa $1 \notin I$. @fig:proj-ideal içindeki resim $I$'yı $R$ içinde çiziyor.

::: figure fig:proj-ideal {fig=a6-proj-ideal width=0.9}
$\mathbb{Z}[\sqrt{-5}]$ halkası ve $I = (2, 1 + \sqrt{-5})$ ideali, karmaşık düzlemde birer kafes olarak. $I$, $a \equiv b \pmod 2$ koşulunu sağlayan bütün $a + b\sqrt{-5}$ elemanlarının kümesidir ve taban hücresinin alanı halkanın hücresinin iki katıdır. Hiçbir elemanın normu $2$ değildir, bu yüzden $I$ esas değildir. $I$, serbest olmayan bir projektif modüldür.
:::

## Elle bir parçalanma

$I$'nın projektif olduğunu göstermek için onu $R^2$'nin bir direkt toplam terimi olarak yazarız. Şunları tanımlayalım:
$$ \psi: R^2 \to I, \quad \psi(r, s) = 2r + (1 + \sqrt{-5})s, \qquad \varphi: I \to R^2, \quad \varphi(x) = \Bigl(-x, \tfrac{1 - \sqrt{-5}}{2}\,x\Bigr) . $$ {#eq:proj-psi-phi}
$\psi$ dönüşümü, $I$'nın tanımı gereğince örtendir. $\varphi$ dönüşümü $\mathbb{Q}(\sqrt{-5})$ cisminde hesaplanır ve değerleri $R^2$ içindedir: $x = 2u + (1 + \sqrt{-5})v$ için şu eşitlik geçerlidir:
$$ \tfrac{1 - \sqrt{-5}}{2}\,x = (1 - \sqrt{-5})u + 3v , $$
çünkü $(1 - \sqrt{-5})(1 + \sqrt{-5}) = 6$. İki dönüşüm de $R$-doğrusaldır.

::: theorem thm:proj-ideal-not-free (Serbest olmayan bir projektif ideal) {lean="none: the proof needs arithmetic in the ring ℤ[√-5], a long computation that is not in Lean yet"}
$R = \mathbb{Z}[\sqrt{-5}]$ ve $I = (2, 1 + \sqrt{-5})$ olsun.

1. $\psi\varphi = \mathrm{id}_I$ olur, bu yüzden $R^2 \cong I \oplus \ker \psi$ ve $I$ projektiftir.
2. $I$ serbest değildir.
3. $\ker \psi \cong I$ olur, bu yüzden $I \oplus I \cong R^2$.
:::

::: proof
1. $x \in I$ için $\psi\varphi(x) = -2x + (1 + \sqrt{-5})\tfrac{1 - \sqrt{-5}}{2}x = -2x + 3x = x$. Böylece $\varphi$, $0 \to \ker \psi \to R^2 \xrightarrow{\psi} I \to 0$ dizisini parçalar ve $R^2 \cong I \oplus \ker \psi$ olur. O zaman $I$, @thm:proj-equivalent gereğince projektiftir.

2. $I$'nın herhangi iki elemanı $x, y$ için $y \cdot x - x \cdot y = 0$ olur. Bu, $R$ içinde $y$ ve $-x$ katsayılı bir bağıntıdır. Bu yüzden $I$'nın iki farklı elemanı aynı tabanda bulunamaz ve $I$'nın bir tabanı en çok bir elemanlıdır. $I \neq 0$ olduğundan taban tek bir $\alpha$ elemanından oluşurdu. O zaman $I = R\alpha$ esas olurdu, oysa esas değildir.

3. $(r, s) \in \ker \psi$ olsun, yani $2r = -(1 + \sqrt{-5})s$. $(r, s) \mapsto s$ dönüşümü $\ker \psi$ üzerinde birebirdir, çünkü $R$ bir bölge olduğundan $r$, $s$ ile belirlenir. Görüntüsü, $(1 + \sqrt{-5})s \in 2R$ olan $s$ elemanlarının kümesidir. $s = a + b\sqrt{-5}$ için $(1 + \sqrt{-5})s = (a - 5b) + (a + b)\sqrt{-5}$ çarpımı ancak ve ancak $a + b$ ve $a - 5b = (a + b) - 6b$ çiftse, yani @eq:proj-ideal gereğince $s \in I$ ise $2R$ içindedir. Böylece $\ker \psi \cong I$ ve madde 1 gereğince $R^2 \cong I \oplus I$ olur.
:::

Madde 2'nin ispatı, değişmeli bir bölgenin sıfırdan farklı her ideali için çalışır: böyle bir ideal ancak ve ancak esas ise serbesttir. Yani bir bölgenin esas olmayan idealleri hiçbir zaman serbest değildir ve teorem, bazılarının yine de projektif olduğunu gösterir.

## İdealin idempotenti

$\varphi\psi: R^2 \to R^2$ bileşkesi, @thm:proj-equivalent içindeki biçim 4 gereğince, görüntüsü $\varphi(I) \cong I$ olan bir idempotenttir. Matrisinin sütunları $\varphi\psi(e_1) = \varphi(2)$ ve $\varphi\psi(e_2) = \varphi(1 + \sqrt{-5})$ değerleridir:
$$ e = \begin{pmatrix} -2 & -1 - \sqrt{-5} \\ 1 - \sqrt{-5} & 3 \end{pmatrix} . $$ {#eq:proj-ideal-idempotent}
İzi $1$'dir. $e^2 = e$ eşitliği doğrudan bir çarpımla kontrol edilir. @sec:proj-idempotents içindeki @alg:proj-idempotent bunu makineyle yapar. $1 - e$ matrisi, görüntüsü $\ker \psi$ olan idempotenttir ve madde 3 bunun $I$'ya izomorf olduğunu gösterdi.

## Steinitz teoremi

$\mathbb{Z}[\sqrt{-5}]$ halkası, $\mathbb{Q}(\sqrt{-5})$ cisminin tam sayılar halkasıdır. Steinitz, bu tür halkalar üzerindeki bütün sonlu üreteçli projektif modülleri tanımladı [@steinitz1911]. Teoremini ispatsız veriyoruz. A7 onu Dedekind bölgeleri için ispatlar ve T2 onu kullanır.

::: theorem thm:proj-steinitz (Steinitz) {lean="none: the Steinitz classification of modules over a Dedekind domain is not in Mathlib"}
$R$, bir sayı cisminin tam sayılar halkası olsun.

1. Sıfırdan farklı $J$ ve $J'$ idealleri için $J \oplus J' \cong R \oplus JJ'$.
2. Her sonlu üreteçli projektif $R$-modülü $P \neq 0$, bir $n \geq 1$ ve sıfırdan farklı bir $J$ ideali için $R^{n - 1} \oplus J$ modülüne izomorftur.
3. Ancak ve ancak $n = m$ ise ve kesirler cisminde sıfırdan farklı bir $\lambda$ için $J' = \lambda J$ ise $R^{n - 1} \oplus J \cong R^{m - 1} \oplus J'$ olur.
:::

$R = \mathbb{Z}[\sqrt{-5}]$ için madde 1, $I \oplus I \cong R \oplus I^2$ verir ve $I^2 = (2)$ (@ex:ufd-ideal-factorization), $R$'ye izomorftur. Bu, @thm:proj-ideal-not-free içindeki madde 3'ün yeniden elde edilmesidir. Teoremdeki madde 3, $I$ bir $\lambda R$ biçiminde olmadığı için $R \oplus I$ modülünün $R^2$'ye izomorf olmadığını söyler. Yani $I$, bir kopya $R$ eklenerek serbest yapılamaz. @sec:proj-stably-free, bunu başaran modüllere bakar.

::: check chk:proj-ideal
1. $4$, $3 + \sqrt{-5}$, $1 + 2\sqrt{-5}$ ve $6$ elemanlarından hangilerinin $I$ içinde olduğunu belirleyin.
2. $\varphi(2)$ ve $\varphi(1 + \sqrt{-5})$ değerlerini hesaplayın ve @eq:proj-ideal-idempotent içindeki sütunları kontrol edin.
3. $\ker \psi$ içinde $(r, s) \neq 0$ olan bir eleman bulun.
:::
