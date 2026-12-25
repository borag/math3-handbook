---
title: Basit modüller
source: content/A6-modules/10-semisimple-modules/01-ssm-simple.md
source_hash: "af8c8b8e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tanım

Bölüm 9, basit modülleri bir bileşim serisinin çarpanları olarak kullandı (@def:flen-composition-series). Burada basit modüller konunun kendisidir. Bunlar daha küçük parçası olmayan modüllerdir, tıpkı asal sayıların daha küçük çarpanı olmayan tam sayılar olması gibi.

::: definition def:ssm-simple-module (Basit modül)
Bir sol $R$-modül $S$ için $S \neq 0$ ise ve tek alt modülleri $0$ ile $S$ ise $S$ modülüne **basit modül** (simple module) denir.
:::

::: lean def:ssm-simple-module
:::

Bir basit modül, sıfırdan farklı her elemanı tarafından üretilir. $s \in S$ ve $s \neq 0$ ise $Rs$, $s = 1s$ elemanını içeren bir alt modüldür, dolayısıyla $Rs = S$ olur. Özellikle basit modül devirlidir. Sonraki sonuç, basit olan bütün devirli modülleri bulur.

::: proposition prop:ssm-simple-cyclic (Basit modüller halkanın bölüm modülleridir)
Bir sol $R$-modül $S$, ancak ve ancak $R$'nin bir maksimal sol ideali $\mathfrak{m}$ için $S \cong R/\mathfrak{m}$ ise basittir. $S$ basitse ve $S$ içinde $s \neq 0$ ise $\operatorname{Ann}(s) = \{ r \in R : rs = 0 \}$ böyle bir idealdir ve $r \mapsto rs$ dönüşümü $R/\operatorname{Ann}(s) \cong S$ verir.
:::

::: proof
Bir sol ideal $I$ için $R/I$ modülünün alt modülleri, @thm:modh-isomorphism-theorems içindeki karşılıkla, $L$ bir sol ideal ve $I \subseteq L \subseteq R$ olmak üzere $L/I$ biçimindedir. Yani $R/I$, ancak ve ancak $I \neq R$ ise ve $I$ ile $R$ arasında ikisinden de farklı hiçbir sol ideal yoksa, yani $I$ bir maksimal sol ideal ise basittir.

$S$ basit ve $s \neq 0$ olsun. $R \to S$, $r \mapsto rs$ dönüşümü $R$-doğrusaldır ve görüntüsü $Rs$, yani $S$'dir. Çekirdeği $\operatorname{Ann}(s)$'dir. Dolayısıyla $R/\operatorname{Ann}(s) \cong S$ olur ve birinci paragrafa göre $\operatorname{Ann}(s)$ bir maksimal sol idealdir.
:::

::: lean prop:ssm-simple-cyclic
:::

## Tam sayılar, polinomlar ve matrisler

$\mathbb{Z}$ üzerinde maksimal idealler, $p$ asal olmak üzere $(p)$ biçimindedir. Yani basit $\mathbb{Z}$-modüller $\mathbb{Z}/p$ grupları, yani mertebesi asal olan gruplardır. Bir $k$ cismi üzerinde $k[x]$ halkasının maksimal idealleri, $p$ indirgenemez olmak üzere $(p)$ biçimindedir (@prop:ufd-pid-irreducible-maximal). Yani basit $k[x]$-modüller, $p$ monik ve indirgenemez olmak üzere $k[x]/(p)$ modülleridir ve $k$ üzerinde boyutları $\deg p$'dir. $k = \mathbb{C}$ için bunlar, üzerinde $x$'in $\lambda$ olarak etki ettiği $\mathbb{C}[x]/(x - \lambda)$ doğrularıdır. $k = \mathbb{R}$ için ayrıca $b^2 < 4c$ olmak üzere $\mathbb{R}[x]/(x^2 + bx + c)$ düzlemleri vardır. $1, x$ tabanıyla $\mathbb{R}[x]/(x^2 + 1)$ üzerinde değişken, dik açılı dönme olarak etki eder ve değişmez kalan hiçbir doğru yoktur.

Değişmeli olmayan bir halka üzerindeki bir modül basit olabilir ve bir bölme halkası üzerinde $1$'den büyük boyuta sahip olabilir. $D$ bir bölme halkası ve $R = M_n(D)$ olsun. Sütun modülü $D^n$, bir matrisin bir sütunla çarpımı yoluyla bir sol $R$-modüldür.

::: proposition prop:ssm-matrix-simple (Bir matris halkasının sütunları) {lean="none: this library has not stated that the column module is simple"}
$D$ bir bölme halkası ve $n \geq 1$ olsun.

1. Sütun modülü $D^n$, basit bir sol $M_n(D)$-modüldür.
2. Her basit sol $M_n(D)$-modül $D^n$'ye izomorftur.
:::

::: proof
1. $v \neq 0$ ve $w$ birer sütun olsun. Bir $v_j$ elemanı $0$ değildir. $A$, $j$. sütunu $w v_j^{-1}$ ve diğer bütün sütunları $0$ olan matris olsun. O zaman $Av = w v_j^{-1} v_j = w$ olur. Yani her $v \neq 0$ için $M_n(D) v = D^n$ olur. Sıfırdan farklı bir alt modül bir $v \neq 0$ içerir, dolayısıyla $D^n$'dir.

2. $C_j$, yalnızca $j$. sütunu sıfırdan farklı olabilen matrisler olsun. Her $C_j$ bir sol idealdir, $A \mapsto A e_j$ dönüşümü $C_j \cong D^n$ izomorfizmasıdır ve $M_n(D) = C_1 \oplus \dots \oplus C_n$ olur. $S$ basit ve $s \neq 0$ olsun. $r \mapsto rs$ dönüşümü $S$ üzerine örtendir, dolayısıyla bir $C_j$ üzerinde sıfırdan farklıdır. $C_j$ üzerindeki çekirdeği, basit modül $C_j$'nin $C_j$'den farklı bir alt modülüdür, yani $0$'dır. Görüntüsü $S$'nin sıfırdan farklı bir alt modülüdür, yani $S$'dir. Böylece $S \cong C_j \cong D^n$ olur.
:::

@prop:ssm-simple-cyclic gereğince $D^n \cong M_n(D)/\mathfrak{m}$ olacak biçimde bir maksimal sol ideal vardır. $s = e_1$ için $\mathfrak{m} = \operatorname{Ann}(e_1)$ ideali, ilk sütunu $0$ olan matrislerden oluşur. $n \geq 2$ için bu maksimal sol ideal iki yanlı ideal değildir, çünkü $E_{1n}$ onun içindedir ama $E_{1n} E_{n1} = E_{11}$ içinde değildir. Bölüm 11, $M_n(D)$ halkasının $0$ ve kendisinden başka iki yanlı idealinin olmadığını gösterir.

Bir $k$ cismi üzerinde sonlu boyutlu bir $R$ cebiri için her basit modül bir $R/\mathfrak{m}$ bölüm modülüdür, dolayısıyla boyutu en çok $\dim_k R$'dir. $R = T_2(k)$, yani üst üçgen $2 \times 2$ matrisler olsun ve $N = kE_{12}$, $N^2 = 0$ olan iki yanlı ideal olsun. $S$ basit olsun. O zaman $NS$, $S$'nin bir alt modülüdür. $NS = S$ ise $S = N(NS) = N^2 S = 0$ olur, bu imkânsızdır. Yani $NS = 0$ olur ve $\begin{bmatrix} a & b \\ 0 & d \end{bmatrix}$ matrisi $S$ üzerinde $\operatorname{diag}(a, d)$ olarak etki eder. Köşegen matrisler $k \times k$ halkasını oluşturur, dolayısıyla $S$, matrisin $a$ ya da $d$ olarak etki ettiği iki doğrudan biridir. İkisi de ortaya çıkar: $k^2$'nin $ke_1$ alt modülü olarak ve $k^2/ke_1$ bölüm modülü olarak.

## Basit bölüm modülleri

@fig:ssm-simple, bir basit modülün alt modül kafesini $\mathbb{Z}/4$'ün alt modül kafesiyle karşılaştırır. $\mathbb{Z}/4$ grubu basit değildir ama basit bir alt modülü, $2\mathbb{Z}/4$, ve basit bir bölüm modülü, $(\mathbb{Z}/4)/(2\mathbb{Z}/4) \cong \mathbb{Z}/2$, vardır.

::: figure fig:ssm-simple {fig=a6-ssm-simple width=0.8}
Solda: basit bir $S$ modülünün alt modülleri, yani iki uç $0$ ve $S$. Sağda: $\mathbb{Z}/4$'ün alt modülleri, üç elemanlı bir zincir. Ortadaki $2\mathbb{Z}/4$ alt modülü basittir, ona göre bölüm modülü de basittir. Vurgu rengi basit adımları işaretler.
:::

::: corollary cor:ssm-simple-quotient (Devirli modüllerin basit bölüm modülleri vardır)
$M \neq 0$ bir devirli sol $R$-modül olsun. O zaman $M$'nin, $M/K$ basit olacak biçimde bir $K$ alt modülü vardır.
:::

::: proof
Bir üreteç $m$ için $I = \operatorname{Ann}(m)$ olmak üzere $M \cong R/I$ yazın (@prop:modh-cyclic). $M \neq 0$ olduğundan $I \neq R$ olur. $P$, $I \subseteq L$ ve $1 \notin L$ olan $L$ sol ideallerinin kümesi olsun ve kapsama ile sıralansın. $P$, $I$'yı içerir. $P$ içindeki bir zincirin birleşimi, $I$'yı içeren ve $1$'i içermeyen bir sol idealdir, dolayısıyla $P$ içinde bir üst sınırdır. Zorn lemması (@thm:fld-zorn) gereğince $P$'nin bir maksimal elemanı $\mathfrak{m}$ vardır. $1$'i içeren bir sol ideal $R$'dir, dolayısıyla $\mathfrak{m}$ bir maksimal sol idealdir. O zaman $K = \mathfrak{m}/I$ için $M/K \cong R/\mathfrak{m}$ olur ve bu, @prop:ssm-simple-cyclic gereğince basittir.
:::

::: lean cor:ssm-simple-quotient
:::

::: pitfall pit:ssm-no-simple-quotient (Basit bölüm modülü olmayan bir modül)
Sonuç, modülün devirli ya da en azından sonlu üreteçli olmasını ister. $\mathbb{Q}$ grubunun basit bölüm grubu yoktur. $\mathbb{Q}$'nun her bölüm grubu bölünebilirdir: her $n \geq 1$ için her eleman, bir elemanın $n$ katıdır. Basit $\mathbb{Z}/p$ grupları bölünebilir değildir, çünkü $p \cdot \mathbb{Z}/p = 0$'dır. $\mathbb{Z}$ grubunda ise öbür kusur vardır: basit bölüm grupları vardır ama basit alt modülü yoktur, çünkü sıfırdan farklı her $n\mathbb{Z}$ alt grubu $\mathbb{Z}$'ye izomorftur.
:::

::: check chk:ssm-simple
1. Bunlardan hangileri basittir: $\mathbb{Z}$ üzerinde $\mathbb{Z}/6$, $\mathbb{Q}[x]$ üzerinde $\mathbb{Q}[x]/(x^2 - 2)$, $\mathbb{C}[x]$ üzerinde $\mathbb{C}[x]/(x^2 + 1)$?
2. $T_2(k)$, bir $k$ cismi üzerinde üst üçgen $2 \times 2$ matrislerin halkası olsun. $k^2$ sütun modülü $T_2(k)$ üzerinde basit midir?
3. $M_2(k)$ halkasının $\operatorname{Ann}(e_2)$ maksimal sol idealini bulun.
:::
