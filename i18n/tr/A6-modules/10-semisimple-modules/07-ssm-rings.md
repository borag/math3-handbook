---
title: Yarı basit halkalar
source: content/A6-modules/10-semisimple-modules/07-ssm-rings.md
source_hash: "12772ac2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bütün modülleri parçalanan halkalar

Bazı halkalarda her modül yarı basittir. Bir cisim üzerinde bu, her alt uzayın bir tümleyeni olduğu anlamına gelir. Açılıştaki $\mathbb{Q}[C_6]$ halkası da aynı özelliğe sahiptir. Halkaya kendi üzerinde bir modül olarak bakmak yeterlidir.

::: definition def:ssm-semisimple-ring (Yarı basit halka)
${}_R R$ sol $R$-modülü yarı basit olduğunda $R$ halkasına **yarı basit halka** (semisimple ring) denir.
:::

::: lean def:ssm-semisimple-ring
:::

::: theorem thm:ssm-ring-modules (Yarı basit bir halka üzerindeki modüller)
Bir $R$ halkası için aşağıdakiler denktir.

1. $R$ yarı basittir.
2. Her sol $R$-modülü yarı basittir.
3. Her sol $R$-modülü projektiftir.
:::

::: proof
1'den 2'ye. Her $M$ modülü, $R$'nin kopyalarının direkt toplamı olan bir $R^{(I)}$ serbest modülünün bölüm modülüdür (@prop:modh-quotient-of-free). Serbest modül yarı basittir ve @prop:ssm-sub-quotient gereğince onun bölüm modülü olan $M$ de yarı basittir.

2'den 3'e. $p : F \to M$ örten olsun, $F$ serbest olsun ve çekirdeği $K$ olsun. 2 gereğince $F$ yarı basittir, dolayısıyla bir $P$ alt modülü için $F = K \oplus P$ olur (@thm:ssm-equivalent). O zaman $p$, $P \cong M$ izomorfizmasına kısıtlanır. Yani $M$, bir serbest modülün direkt toplam terimidir ve projektiftir (@thm:proj-equivalent).

3'ten 1'e. $L$ bir sol ideal olsun. $R/L$ modülü projektiftir, bu yüzden $0 \to L \to R \to R/L \to 0$ tam dizisi parçalanır (@thm:proj-equivalent). Dolayısıyla $L$'nin $R$ içinde bir tümleyeni vardır ve @thm:ssm-equivalent gereğince $R$ yarı basittir.
:::

::: lean thm:ssm-ring-modules
:::

::: corollary cor:ssm-ring-finite (Yarı basit bir halka sonlu bir toplamdır) {lean="none: this library has not stated the finite direct sum and the finite number of simple modules yet"}
$R$ yarı basit bir halka olsun. O zaman sonlu sayıda basit sol $L_a$ ideali için $R = L_1 \oplus \dots \oplus L_N$ olur. Her basit sol $R$-modülü bir $L_a$'ya izomorftur, bu yüzden $R$'nin izomorfizma farkıyla yalnızca sonlu sayıda basit modülü vardır.
:::

::: proof
@thm:ssm-equivalent gereğince basit sol $L_a$ idealleriyle $R = \bigoplus_{a \in I} L_a$ yazılır. $1$ elemanının sıfırdan farklı bileşenleri sonlu sayıdadır, bu yüzden $1$ sonlu bir $\bigoplus_{a \in F} L_a$ toplamında yer alır. Bu toplam $1$'i içeren bir sol idealdir, dolayısıyla $R$'ye eşittir ve $I = F$ olur. $S$ basit olsun ve $S$ içinde $s \neq 0$ alalım. $R \to S$, $r \mapsto rs$ dönüşümü örtendir, bu yüzden bir $L_a$ üzerinde sıfırdan farklıdır. @thm:ssm-schur gereğince bu bir $L_a \cong S$ izomorfizmasıdır.
:::

Yani $R$, sol modül olarak sonlu uzunlukludur ve basit modüller $R$'nin toplam terimleridir. Bunları tiplerine göre $R \cong S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$ biçiminde gruplayın. O zaman @thm:lmod-end-of-r ve @thm:ssm-end-isotypic şunu verir:
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) , $$
burada $D_i = \operatorname{End}_R(S_i)$ olur. Bölüm 11 bunu Artin-Wedderburn teoremine dönüştürür.

## Örnekler

::: proposition prop:ssm-matrix-ring (Matris halkaları ve çarpımlar)
1. Bir $D$ bölme halkası ve $n \geq 1$ için $M_n(D)$ yarı basit bir halkadır.
2. Yarı basit halkaların sonlu bir $R_1 \times \dots \times R_r$ çarpımı yarı basit bir halkadır.
:::

::: proof
1. @prop:ssm-matrix-simple ispatında, her $C_j \cong D^n$ basit olmak üzere $M_n(D) = C_1 \oplus \dots \oplus C_n$ olur.

2. $R = R_1 \times \dots \times R_r$ olsun ve $e_i$, $i$. yerinde $1$, diğer yerlerde $0$ olan eleman olsun. O zaman sol modül olarak $R = Re_1 \oplus \dots \oplus Re_r$ olur ve $Re_i = 0 \times \dots \times R_i \times \dots \times 0$ olur. $R$ halkası $Re_i$ üzerinde $R_i$ çarpanı aracılığıyla etki eder, bu yüzden $Re_i$'nin $R$-alt modülleri $R_i$'nin sol idealleridir. $R_i$ yarı basit olduğundan $Re_i$ basit $R$-modüllerinin toplamıdır, dolayısıyla $R$ de öyledir.
:::

::: lean prop:ssm-matrix-ring
:::

Yani her sonlu $\prod M_{n_i}(D_i)$ çarpımı yarı basittir. Cisimler yarı basittir. Her $n$ için $\mathbb{Q}[C_n]$ ve kare çarpanı olmayan $n$ için $\mathbb{Z}/n$ de cisimlerin çarpımı olarak yarı basittir. @thm:ssm-ring-modules gereğince bunlar üzerindeki her modül yarı basittir. $\mathbb{Z}/4$ halkası yarı basit değildir (@fig:ssm-simple), $\mathbb{F}_2[C_2]$ de değildir (@prop:ssm-f2-c2).

$\mathbb{Z}$ halkası yarı basit değildir: sıfırdan farklı $n\mathbb{Z}$ idealleri $\mathbb{Z}$'ye izomorftur, bu yüzden basit alt modülü yoktur. Teoremin üçüncü biçiminde, $\mathbb{Z}/2$ modülü serbest olmadığı için $\mathbb{Z}$ üzerinde projektif değildir (@thm:proj-pid-free). Aynı nedenlerle $k[x]$ yarı basit değildir. Yarı basit bir halka sonlu uzunlukludur (@cor:ssm-ring-finite) ve bu halkaların ideallerinin sonsuz zincirleri vardır.

Üst üçgen matrislerin $T_2(k)$ halkası sonlu uzunlukludur, buna rağmen yarı basit değildir. Sütun modülü $k^2$'nin $ke_1$ alt modülü vardır (@pit:ssm-schur-converse). İkinci elemanı $c \neq 0$ olan bir vektör $k^2$'yi üretir, çünkü $E_{22}$ ve $E_{12}$ onu $ce_2$ ve $ce_1$'e götürür. Dolayısıyla alt modüller $0$, $ke_1$ ve $k^2$'dir ve $ke_1$'in tümleyeni yoktur. Yani $k^2$ yarı basit değildir ve @thm:ssm-ring-modules uygulanır. Bölüm 12 bu eksikliği Jacobson radikali ile ölçer.

::: example ex:ssm-f2-c3 ($\mathbb{F}_2[C_3]$ halkası ve permütasyon modülü)
$C_3 = \langle g \rangle$ olmak üzere $R = \mathbb{F}_2[C_3]$ olsun. @thm:ssm-cyclic-group gereğince bu halka yarı basittir; $\mathbb{F}_2$ üzerinde $x^3 - 1 = (x + 1)(x^2 + x + 1)$ olur. $e = 1 + g + g^2$ elemanı için $ge = e$ olur, dolayısıyla $e^2 = 3e = e$ olur. O zaman $f = 1 + e = g + g^2$ için de $f^2 = f$ ve $ef = 0$ olur. Böylece
$$ R = Re \oplus Rf , \qquad Re = \{0, e\} \cong \mathbb{F}_2 , \qquad Rf = \{0, f, 1 + g, 1 + g^2\} \cong \mathbb{F}_4 . $$
$Re$ üzerinde $g$ elemanı $1$ olarak etki eder. $Rf$ üzerinde ise birim elemanı $f$ olan $\mathbb{F}_4$ cisminde mertebesi $3$ olan bir eleman olarak etki eder. @cor:ssm-ring-finite gereğince bunlar iki basit $R$-modülüdür.

Şimdi $C_3$, $V = \mathbb{F}_2^3$ uzayının koordinatlarını bir devir içinde permüte etsin. @thm:ssm-ring-modules gereğince $V$ yarı basittir. Gerçekten de $V = eV \oplus fV$ olur; burada $eV$, $(1, 1, 1)$ doğrusudur ve $fV$, koordinat toplamı $0$ olan vektörlerin düzlemidir. $\mathbb{F}_2$ içinde $1 + 1 + 1 = 1$ olduğundan bunlar yalnızca $0$'da kesişir. $\mathbb{F}_3$ üzerinde aynı modül yarı basit değildir: orada $1 + 1 + 1 = 0$ olur, bu yüzden $(1, 1, 1)$ doğrusu toplamı $0$ olan düzlemin içinde yer alır. Burada $\mathbb{F}_3$ üzerinde $x^3 - 1 = (x - 1)^3$ olduğundan $V \cong \mathbb{F}_3[x]/((x - 1)^3)$ olur. Alt modülleri, @thm:ssm-operator ispatındaki gibi bir zincir oluşturur, dolayısıyla doğrunun tümleyeni yoktur.
:::

::: check chk:ssm-rings
1. $\mathbb{Z}/30$ yarı basit bir halka mıdır? $\mathbb{Z}/12$ yarı basit bir halka mıdır?
2. $M_2(\mathbb{C}) \times \mathbb{C}$ halkasının izomorfizma farkıyla kaç basit modülü vardır?
3. $M_2(k)$ halkasının hangi sol idealleri basittir? $M_2(k)$'yi iki basit sol idealin toplamı olarak iki farklı biçimde ayrıştırın.
:::
