---
title: Bütün boyutlar ve bütün yerler
source: content/T8-diophantine-approximation/09-subspace-theorem/08-dsub-general.md
source_hash: "bc47a285"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dsub-three teoreminin ispatı bir cisim ile onun dualini kullandı. $n \geq 4$ için Schmidt, Mahler'in dış çarpımlardan kurduğu cisimleri kullanır.

## Bileşik cisimler

$1 \leq p \leq n - 1$ ve $N = \binom np$ olsun. İndislerin bir $I = \{i_1 < \dots < i_p\}$ kümesi için $L_I = L_{i_1}\wedge\dots\wedge L_{i_p}$ dış çarpımı, $\Lambda^p\mathbb{R}^n = \mathbb{R}^N$ üzerinde bir doğrusal formdur. Katsayıları $M$'nin $p \times p$ minörleridir ve $N$ tane $L_I$ formu bağımsızdır. $\Pi_c(Q)$ cisminin *$p$-inci bileşiği*, $c_I = \sum_{i\in I}c_i$ olmak üzere $\lvert L_I(X)\rvert \leq Q^{c_I}$ cismidir. Bütün $c_I$ sayılarının toplamı $\binom{n-1}{p-1}\sum c_i = 0$ olur, bu yüzden bu, $\Lambda^p\mathbb{Z}^n$ kafesi için aynı türden bir cisimdir.

Mahler'in bileşik cisimler üzerine teoremi [@schmidt1980], bu cismin $\nu_1 \leq \dots \leq \nu_N$ minimumlarını $\Pi_c(Q)$ cisminin minimumlarıyla karşılaştırır. $N$ tane $\lambda_{i_1}\cdots\lambda_{i_p}$ çarpımını artan sırayla $\pi_1 \leq \dots \leq \pi_N$ olarak dizin. O zaman bütün $j$'ler için $c\,\pi_j \leq \nu_j \leq C\pi_j$ olur; burada $c, C > 0$ yalnızca $n$'ye bağlıdır. $v_1, \dots, v_n$ vektörleri $\Pi_c(Q)$ cisminin minimumlarına ulaşıyorsa, $v_I = v_{i_1}\wedge\dots\wedge v_{i_p}$ çarpımının normu en çok $p!\,\lambda_{i_1}\cdots\lambda_{i_p}$ olur.

## Yeni olan adım

$x \neq 0$, $\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$ koşulunu sağlayan bir tam sayı noktası olsun ve $q_0 \geq 1$, en çok $Q^{-\delta}$ olan minimumların sayısı olsun. @eq:dsub-product gereğince $\lambda_n/\lambda_{q_0}$ en az bir sabit çarpı $Q^{n\delta/(n-1)}$ kadardır. Bu oran, $j \geq q_0$ olan en çok $n - 1$ tane $\lambda_{j+1}/\lambda_j$ oranının çarpımıdır. Bu yüzden en az bir $q \geq q_0$ için $\lambda_{q+1}/\lambda_q \geq c'Q^{\delta/(n-1)}$ olur. $\lambda_{q+1} > Q^{-\delta}$ olduğundan $x$ noktası, $v_1, \dots, v_q$ vektörlerinin $S_q$ germesinde yatar.

$p = n - q$ alın. En büyük çarpım olan $\pi_N$, $\lambda_{q+1}\cdots\lambda_n$ çarpımıdır ve bir sonraki $\pi_{N-1} = \lambda_q\lambda_{q+2}\cdots\lambda_n$ olur. Bu yüzden $\nu_{N-1}/\nu_N$ en çok bir sabit çarpı $Q^{-\delta/(n-1)}$ kadardır. Demek ki boşluk artık, @thm:dsub-penultimate teoremindeki gibi, son iki minimum arasındadır. Büyük $Q$ için, $I \neq \{q+1, \dots, n\}$ olan $N - 1$ tane $v_I$ çarpımının normları $\nu_N$'den küçüktür. Bu yüzden bu çarpımlar ilk $N - 1$ minimumun hiperdüzlemini gerer. Bu, $X\wedge v_1\wedge\dots\wedge v_q = 0$ hiperdüzlemidir ve $S_q$'yu belirler.

Geriye iki nokta kalır ve ispatın asıl işi bunlardır [@schmidt1980, Bölüm VI; @bombierigubler2006, Bölüm 7]. Birincisi, @thm:dsub-penultimate yalnızca küçük bir oran değil, $\nu_{N-1} \leq Q^{-\delta'}$ olmasını gerektirir. Bunu, @thm:dsub-three teoreminin ispatındaki Durum 2'de olduğu gibi, üslerin Davenport lemmasıyla değiştirilmesi verir. İkincisi, @thm:dsub-penultimate için verdiğimiz ispat yalnızca bağımsızlığı varsaydı, bu yüzden $L_I$ formlarına uygulanır ve $S_q$ alt uzayları sonlu sayıdadır. Bu iki noktayla kaynaklar @thm:dsub-parametric teoremini, dolayısıyla @thm:dsub-subspace teoremini bütün $n$'ler için ispatlar.

## Sonlu sayıda yer

$K$ bir sayı cismi olsun; @sec:drot-places kısmındaki $\lvert\cdot\rvert_v$ mutlak değerlerini, çarpım formülü geçerli olacak biçimde normalleştirilmiş olarak alalım. $S$, $K$'nin sonsuz yerleri içeren sonlu bir yerler kümesi olsun ve $\mathcal{O}_S$, bütün $v \notin S$ için $\lvert x\rvert_v \leq 1$ olan $x \in K$ elemanlarının halkası olsun. Bir $x \in K^n$, $x \neq 0$ noktasının yüksekliği, çarpım bütün yerler üzerinden alınmak üzere, $H(x) = \prod_v\max_i\lvert x_i\rvert_v$ sayısıdır. $\mathbb{Z}^n$'nin ilkel bir noktası için bu $\lvert x\rvert$ olur.

::: theorem thm:dsub-p-adic (Birden fazla yerle alt uzay teoremi) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
$n \geq 2$ olsun ve her $v \in S$ için $L_{1v}, \dots, L_{nv}$, $n$ değişkenli, katsayıları $K_v$'de olan ve bu katsayıları $K$ üzerinde cebirsel olan doğrusal bağımsız doğrusal formlar olsun. $\delta > 0$ olsun. O zaman $x \in \mathcal{O}_S^n$, $x \neq 0$ olan ve
$$ \prod_{v\in S}\prod_{i=1}^n\lvert L_{iv}(x)\rvert_v < H(x)^{-\delta} $$ {#eq:dsub-p-adic}
eşitsizliğini sağlayan noktalar, $K^n$'nin sonlu sayıda öz alt uzayının birleşiminde yatar.
:::

Bu teoreme **p-adik alt uzay teoremi** (p-adic subspace theorem) denir; onu 1977'de Schlickewei ispatladı [@schlickewei1977]. Biz ispatlamıyoruz [@bombierigubler2006, Bölüm 7; @evertsegyory2015, Bölüm 3]. $K = \mathbb{Q}$ ve $S = \{\infty\}$ için $\mathcal{O}_S = \mathbb{Z}$ olur ve $H(x) \leq \lvert x\rvert$ olduğundan bu ifade @thm:dsub-subspace teoremini içerir. @sec:dsub-uses kısmı $K = \mathbb{Q}$ durumunu, Bölüm 10 ise birim denklemleri için genel durumu kullanır.

$n = 2$ için alt uzaylar, Roth eşitsizliğinin çözümlerinden geçen doğrulardır. 2026-12-25 tarihinde, bildiğimiz hakemli literatürde, derecesi en az $3$ olup her $\varepsilon > 0$ için hesaplanabilir bir sınırın bilindiği hiçbir cebirsel sayı yoktur (@rem:drot-ineffective). Bu yüzden genel olarak, bilinen hiçbir yöntem bütün çözümleri içeren sonlu bir alt uzaylar kümesini hesaplamaz. 11 Aralık 2026 tarihli, hakemli olmayan bir ön baskı [@openai2026al], Vojta'nın kesilmiş yükseklik sanısının sayı cisimleri üzerinde etkin bir biçimini ispatladığını ileri sürer. Projektif uzaydaki hiperdüzlemler için Vojta sanısı alt uzay teoreminin biçimindedir; bu açıklama bizimdir, özetin bir önermesi değildir. Bu kitabın hiçbir sonucu ona dayanmaz.

::: check chk:dsub-general
1. $n = 4$ ve $p = 2$ için altı $I$ kümesini ve $c_I$ üslerini listeleyin ve toplamlarının $0$ olduğunu kontrol edin.
2. $X\wedge v_1\wedge\dots\wedge v_q = 0$ hiperdüzlemi neden her $I \neq \{q+1, \dots, n\}$ için $v_I$'yı içerir?
3. $K = \mathbb{Q}$ ve $S = \{\infty, 2\}$ için, $x = (4, 6) \in \mathbb{Z}[\frac12]^2$ noktasının $H(x)$ yüksekliğini hesaplayın.
:::
