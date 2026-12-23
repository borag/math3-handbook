---
title: "Hopf formülü"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/06-grss-hopf.md
source_hash: "3404fbef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sunumun iki homoloji grubu

Her $G$ grubu, bir serbest $F$ grubunun bir $F/R$ bölüm grubudur. Birinci homoloji grubu, @prop:grco-h1-homology gereğince $F/R[F, F]$'dir. İkincisinin de $F$ ve $R$ cinsinden bir formülü vardır. $[F, R]$, $x \in F$ ve $r \in R$ olan bütün $[x, r]$ komütatörlerinin ürettiği alt grup olsun. Bu, normaldir ve $R \cap [F, F]$'dedir.

::: theorem thm:grss-hopf (Hopf formülü) {lean="none: the proof needs Hopf's formula for the second homology of a group, which Mathlib does not have"}
$F$ bir serbest grup ve $R$ bir normal alt grup olmak üzere $G = F/R$ olsun. O zaman
$$ H_2(G, \mathbb{Z}) \cong (R \cap [F, F]) / [F, R] . $$ {#eq:grss-hopf}
:::

::: proof
$R \subseteq F$ için, aşikâr $\mathbb{Z}$ modülüyle, @eq:grss-left-five beş terimini kullanırız:
$$ H_2(F, \mathbb{Z}) \to H_2(G, \mathbb{Z}) \to H_1(R, \mathbb{Z})_G \to H_1(F, \mathbb{Z}) \to H_1(G, \mathbb{Z}) \to 0 . $$ {#eq:grss-hopf-five}
@thm:grco-free gereğince $H_2(F, \mathbb{Z})$ grubu $0$'dır. Sonra $H_1(R, \mathbb{Z}) = R/[R, R]$'dir ve $G$, @prop:grss-action-rows önermesindeki gibi, eşlenik alarak etki eder. Kodeğişmezler için bütün $xrx^{-1}r^{-1}$'lere göre bölüm alırız. Demek ki $H_1(R, \mathbb{Z})_G = R/[F, R]$'dir. $H_1(F, \mathbb{Z}) = F/[F, F]$'ye giden dönüşüm bir kenar morfizmasıdır ve onu $R \subseteq F$ indükler. Çekirdeği $(R \cap [F, F])/[F, R]$'dir ve tamlık gereğince bu, $H_2(G, \mathbb{Z})$'dir.
:::

@eq:grss-hopf formülüne **Hopf formülü** (Hopf's formula) denir [@hopf1942a]. @fig:grss-hopf alt grupları gösterir. Formül, $H_2(G, \mathbb{Z})$'nin, $G$'nin komütatörlerin çarpımı olan bağıntılarını, her grupta bulunanlar farkıyla, ölçtüğünü söyler: bir $r$ bağıntısıyla bir $[x, r]$ komütatörü her zaman bir bağıntıdır. Sağ taraf $F$ ve $R$'den bağımsız gibi görünmez, ama sol taraf bağımsız olduğunu gösterir. Sonlu $G$ için bu gruba $G$'nin *Schur çarpanı* denir.

::: figure fig:grss-hopf {fig=a10-grss-hopf width=0.95}
Hopf formülündeki alt gruplar. Bir çizgi, bir grubu onun üstündeki daha büyük bir grupla birleştirir. Renkli çizgi $H_2(G, \mathbb{Z})$ bölüm grubudur ve $R[F, F]$'nin üstündeki çizgi $H_1(G, \mathbb{Z})$'dir.
:::

## Birbiriyle değişmeli iki eleman

::: example ex:grss-hopf-product (İki devirli grup)
$G = C_m \times C_n$ olsun, $F$, $x$ ve $y$ üzerinde serbest olsun ve $R$, $x^m$, $y^n$ ve $z = [x, y]$'nin ürettiği normal alt grup olsun. $d = \gcd(m, n)$ koyun. $H_2(G, \mathbb{Z}) \cong \mathbb{Z}/d$ olduğunu gösteriyoruz.

*En çok $d$.* $E = F/[F, R]$ olsun. $R$'nin $E$'deki görüntüsü merkezîdir. Demek ki onu $x^m$, $y^n$ ve $z$'nin görüntüleri üretir. $E$'nin merkezî $\langle z \rangle$ alt grubuna göre bölüm grubunu, orada değişmeli olan $x$ ve $y$ üretir. Demek ki $[E, E] = \langle z \rangle$'dir ve $(R \cap [F, F])/[F, R] = \langle z \rangle$ devirlidir. $z$, $E$'de merkezî olduğundan $[x^k, y] = z^k$'dir. Ama $x^m$ merkezîdir, dolayısıyla $z^m = [x^m, y] = 1$'dir. Aynı biçimde $z^n = [x, y^n] = 1$'dir. Demek ki $z$'nin mertebesi $d$'yi böler.

*En az $d$.* $U$, $\mathbb{Z}/d$ üzerinde, köşegeninde $1$ olan üst üçgen $3 \times 3$ matrislerin grubu olsun. $e_{ij}$, $(i, j)$'de tek bir $1$'i olan matris olsun. $x$'i $X = 1 + e_{12}$'ye ve $y$'yi $Y = 1 + e_{23}$'e gönderin. O zaman $X^m = 1 + me_{12} = 1$ ve $Y^n = 1$'dir ve $[X, Y] = 1 + e_{13}$, mertebesi $d$ olan merkezî bir elemandır. Demek ki $R$, $U$'nun merkezine ve $[F, R]$, $1$'e gider. $z$'yi, mertebesi $d$ olan bir elemana gönderen bir $E \to U$ homomorfizması elde ederiz.
:::

Demek ki $\gcd(m, n) > 1$ ise mertebeleri $m$ ve $n$ olan, birbiriyle değişmeli iki eleman, değişmeli olmadıkları bir merkezî genişlemeye kaldırılabilir ve komütatörlerinin mertebesi $\gcd(m, n)$'yi bölen her sayı olabilir. $H_2$'deki bir sınıfın kaydettiği budur. Bölüm 5'teki Künneth teoremi aynı grubu $\mathbb{Z}/m \otimes \mathbb{Z}/n$ olarak verir.

::: check chk:grss-hopf
1. Bir $G$ serbest grubu için @eq:grss-hopf formülünde $F = G$ ve $R = 1$ kullanın. Ne söyler?
2. $G$, tek bir $r$ bağıntısı olan bir sunumla verilmiş olsun ve $r \notin [F, F]$ olduğunu varsayın. $H_2(G, \mathbb{Z}) = 0$ olduğunu gösterin. $F/[F, F]$'nin burulmasız olduğunu kullanın.
3. $H_2(C_4 \times C_6, \mathbb{Z})$ ve $H_2(\mathbb{Z}^2, \mathbb{Z})$'yi bulun.
:::
