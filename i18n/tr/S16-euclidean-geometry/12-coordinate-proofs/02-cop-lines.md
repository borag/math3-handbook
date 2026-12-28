---
title: Doğrular ve eğimler
source: content/S16-euclidean-geometry/12-coordinate-proofs/02-cop-lines.md
source_hash: "ef061f02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S14'te bir doğruya $y = mx + b$ denklemi verilmişti ve $m$ eğimi, düşey değişimin yatay değişime bölümüydü. O cilt, eğimin seçtiğimiz iki noktaya bağlı olmadığını benzer üçgenlerle gösterdi ve dik doğruların eğimlerini çeyrek dönüşle buldu. Bu kısım aynı sonuçları @sec:cop-axes üzerinden ispatlar. Denklemi $y = mx + k$ diye yazarız, çünkü sonraki kısımlar $b$ harfini bir koordinat için kullanır.

## Bir doğrunun denklemi

::: proposition prop:cop-line (Bir doğrunun denklemi)
(a) Düşey bir doğru, bir $a$ sayısı için $x = a$ olan $(x, y)$ noktalarının kümesidir.

(b) $\ell$ düşey olmayan bir doğru olsun. $\ell$ üzerindeki herhangi iki farklı $(x_1, y_1)$ ve $(x_2, y_2)$ noktası için $x_1 \ne x_2$ olur ve
$$ m = \frac{y_2 - y_1}{x_2 - x_1} $$
bölümü bütün bu ikililer için aynıdır. Bu, $\ell$ doğrusunun eğimidir. $\ell$ doğrusunun $y = mx + k$ olan noktaların kümesi olmasını sağlayan bir $k$ sayısı vardır.

(c) Tersine, her $m$ ve $k$ sayısı için $y = mx + k$ olan noktalar, düşey olmayan bir doğru oluşturur.
:::

::: proof
\(a) maddesi @lem:cop-vertical lemmasıdır.

(b) Önce $\ell$ doğrusunun her düşey $v$ doğrusunu tek bir noktada kestiğini gösterelim. $\ell \ne v$ olduğu için $\ell$, $v$ doğrusunu en fazla bir kez keser (@thm:prf-lines-meet-once). $\ell$ ile $v$'nin paralel olduğunu varsayalım. $x$ ekseni $v$ doğrusuna diktir, bu yüzden @cor:pll-perp-to-parallel gereği $\ell$ doğrusunu keser ve ona diktir. O zaman $\ell$ düşeydir, bu ise yanlıştır. Demek ki $\ell$, $v$ doğrusunu keser. Böylece her $x$ sayısı için $\ell$ doğrusunun $x$ koordinatı bu sayı olan tek bir noktası vardır ve $\ell$ üzerindeki iki farklı noktanın $x$ koordinatları farklıdır.

Şimdi $\ell$ üzerinde üç farklı $P_1$, $P_2$, $P_3$ noktası alın. $\ell$ üzerindeki cetvel aksiyomuna göre bunlardan biri öbür ikisinin arasındadır. Numaralandırmayı $P_2$, $P_1$ ile $P_3$ arasında olacak şekilde yapın. $t = P_1 P_2 / P_1 P_3$ ile @prop:cop-section, $x_2 - x_1 = t(x_3 - x_1)$ ve $y_2 - y_1 = t(y_3 - y_1)$ verir; ayrıca $x_3 - x_2 = (1 - t)(x_3 - x_1)$ ve $y_3 - y_2 = (1 - t)(y_3 - y_1)$ olur. Yani $P_1 P_2$, $P_2 P_3$ ve $P_1 P_3$ ikilileri aynı bölümü verir. Şimdi $\ell$ üzerindeki herhangi iki $PQ$ ve $RS$ ikilisini alın. $P, Q, R$ ve $Q, R, S$ üçlüleri, $PQ$, $QR$ ve $RS$ ikililerinin aynı bölümü verdiğini gösterir. Noktalardan ikisi aynıysa bir üçlü yeter. Böylece bütün ikililer aynı $m$ sayısını verir.

$\ell$ üzerinde bir $(x_0, y_0)$ noktası sabitleyin ve $k = y_0 - m x_0$ olsun. $\ell$ üzerindeki her $(x, y)$ noktası için $y - y_0 = m(x - x_0)$ olur, yani $y = mx + k$ bulunur. Tersine, $y = mx + k$ olsun. $\ell$ üzerindeki $x$ koordinatlı noktanın $y$ koordinatı $mx + k = y$ olur. Yani bu nokta $(x, y)$ noktasıdır ve $(x, y)$ noktası $\ell$ üzerindedir.

(c) $(0, k)$ ve $(1, m + k)$ noktaları farklı düşey doğrular üzerindedir, bu yüzden bu noktalardan geçen doğru düşey değildir. (b) gereği eğimi $\frac{(m + k) - k}{1 - 0} = m$ olur ve $(0, k)$ noktasından geçtiği için denklemi $y = mx + k$ olur. Demek ki $y = mx + k$ olan noktalar bu doğrunun noktalarıdır.
:::

Düşey bir doğrunun eğimi tanımsızdır, çünkü yatay değişim $x_2 - x_1$ sıfırdır. Her doğrunun, $p$ ve $q$ ikisi birden 0 olmayacak biçimde, $px + qy = r$ denklemi vardır: $x = a$ için $p = 1$ ve $q = 0$ alın, $y = mx + k$ için $p = -m$ ve $q = 1$ alın.

## Paralel ve dik doğrular

::: theorem thm:cop-parallel (Paralel doğruların eğimleri eşittir)
Düşey olmayan iki farklı doğru, ancak ve ancak eğimleri eşitse paraleldir. İki farklı düşey doğru paraleldir ve düşey bir doğru, düşey olmayan her doğruyu keser.
:::

::: proof
Doğrular $y = m_1 x + k_1$ ve $y = m_2 x + k_2$ olsun. Ortak bir nokta için $m_1 x + k_1 = m_2 x + k_2$ olur. $m_1 = m_2$ ise doğrular farklı olduğundan $k_1 \ne k_2$ olur ve denklemin çözümü yoktur: doğrular paraleldir. $m_1 \ne m_2$ ise denklemin $x = \frac{k_2 - k_1}{m_1 - m_2}$ çözümü vardır ve doğrular kesişir. Düşey doğrularla ilgili iddialar @thm:cop-coordinates ve @prop:cop-line ispatlarındadır.
:::

::: theorem thm:cop-perpendicular (Dik doğrular)
Eğimleri $m_1$ ve $m_2$ olan, düşey olmayan iki doğru ancak ve ancak şu eşitlik sağlanırsa birbirine diktir:
$$ m_1 m_2 = -1 . $$
Düşey bir doğru yatay doğrulara, yani eğimi 0 olan doğrulara diktir; başka hiçbir doğruya dik değildir.
:::

::: proof
$m_1 = m_2$ ise doğrular paraleldir ya da aynıdır, yani dik değildir ve $m_1 m_2 = m_1^2 \ge 0$ sayısı $-1$ değildir. O hâlde $m_1 \ne m_2$ olsun. @thm:cop-parallel gereği doğrular bir $P = (p, q)$ noktasında kesişir. @fig:cop-slopes (b) içindeki gibi şu noktaları alın:
$$ Q = (p + 1,\ q + m_1) , \qquad R = (p + 1,\ q + m_2) . $$
$Q$ noktası birinci doğru üzerindedir, çünkü $P$ noktasının bir adım sağındadır ve eğim $m_1$'dir. $R$ noktası da ikinci doğru üzerindedir. $Q$ ve $R$ noktaları aynı düşey doğru üzerindedir ve $Q \ne R$ olur. @eq:cop-distance ve @prop:cop-level-distance gereği
$$ PQ^2 = 1 + m_1^2 , \qquad PR^2 = 1 + m_2^2 , \qquad QR^2 = (m_1 - m_2)^2 = m_1^2 - 2 m_1 m_2 + m_2^2 . $$
Böylece
$$ PQ^2 + PR^2 - QR^2 = 2 + 2 m_1 m_2 . $$
$m_1 m_2 = -1$ ise bu sayı 0'dır, yani $PQ^2 + PR^2 = QR^2$ olur ve Pisagor bağıntısının karşıtı (@thm:pyt-converse) gereği $QPR$ açısı dik açıdır. Doğrular dik ise $QPR$ açısı dik açıdır, bu yüzden Pisagor bağıntısı (@thm:pyt-similar) gereği $PQ^2 + PR^2 = QR^2$ olur ve $m_1 m_2 = -1$ bulunur.

$v$ düşey bir doğru olsun. @thm:cop-coordinates gereği her yatay doğru ona diktir. Tersine, $\ell \perp v$ olsun. $v$ doğrusu $y$ eksenidir ya da ona paraleldir, bu yüzden $\ell$ doğrusu $y$ eksenine diktir (@cor:pll-perp-to-parallel) ve $\ell$ yataydır.
:::

::: figure fig:cop-slopes {fig=s16-cop-slopes width=0.8}
(a) Eğimi $\tfrac12$ olan paralel doğrular: yatay değişimi 2, düşey değişimi 1 olan eğim üçgenleri iki doğruda da aynıdır. (b) $P$ noktasından geçen, eğimleri $m_1$ ve $m_2$ olan doğrular. $Q$ ve $R$ noktaları, iki doğru üzerinde $P$ noktasının bir adım sağındadır ve $QR$ düşeydir, uzunluğu $|m_1 - m_2|$'dir.
:::

S14'te $-\frac{1}{m}$ sayısına $m$'nin çarpmaya göre tersinin ters işaretlisi denmişti ve bu koşul, bir eğim üçgenini çeyrek tur döndürerek ispatlanmıştı. Burada ispat, Pisagor bağıntısını ve karşıtını kullanır. İki ispat farklı bilgilere dayanır ve aynı koşulu verir.

::: example ex:cop-foot (Bir noktanın bir doğruya uzaklığı)
$P = (6, 1)$ noktasının $y = 2x - 1$ denklemli $\ell$ doğrusuna uzaklığını bulun.

$P$ noktasından $\ell$ doğrusuna en kısa doğru parçası dikmedir (@thm:iso-shortest). $P$ noktasından geçen ve $\ell$ doğrusuna dik olan doğrunun eğimi $-\frac12$'dir, bu yüzden denklemi $y - 1 = -\frac12 (x - 6)$, yani $x + 2y = 8$ olur. Dikme ayağı $F$ iki doğru üzerindedir: $x + 2(2x - 1) = 8$ denkleminden $x = 2$ ve $y = 3$ bulunur. Demek ki $F = (2, 3)$ ve uzaklık $PF = \sqrt{4^2 + 2^2} = 2\sqrt5 \approx 4.47$ olur.
:::

## Büyütmeler

Bölüm 6 benzer üçgenleri inceledi ve S12 benzer şekilleri bir büyütmeyle oluşturdu. Koordinatlarla bir büyütme kısa bir formüldür.

::: proposition prop:cop-enlargement (Koordinatlarda bir büyütme)
$k > 0$ olsun ve $E$ dönüşümü her $(x, y)$ noktasını $(kx, ky)$ noktasına götürsün. O zaman bütün $P$ ve $Q$ noktaları için $E(P) E(Q) = k \cdot PQ$ olur. Yani $E$, her üçgeni oranı $k$ olan benzer bir üçgene, her doğruyu da kendisine paralel bir doğruya ya da kendisine götürür.
:::

::: proof
@eq:cop-distance gereği $E(P) E(Q)^2 = (k x_2 - k x_1)^2 + (k y_2 - k y_1)^2 = k^2 \cdot PQ^2$ olur. $PQR$ üçgeni, üç kenarı $k$ kat uzun olan bir üçgene gider, bu yüzden iki üçgen KKK benzerlik kuralına göre (@thm:smr-sss) benzerdir. $y = mx + c$ doğrusu, $X = kx$ ve $Y = ky$ için $Y = mX + kc$ denklemini sağlayan $(kx, k(mx + c))$ noktalarına gider: eğimi aynı olan bir doğru. $x = a$ düşey doğrusu $x = ka$ düşey doğrusuna gider.
:::

$O$ noktası sabit kalır ve her $P$ noktası, $OP$ ışını üzerinde, $O$ noktasına uzaklığının $k$ katına gider. Bu, S12'deki merkezi $O$ ve çarpanı $k$ olan büyütmedir.

::: check chk:cop-lines
1. $(-1, 4)$ ve $(3, -4)$ noktalarından geçen doğrunun eğimini ve denklemini bulun.
2. $y = \frac23 x + 1$ ve $3x + 2y = 5$ doğruları paralel mi, dik mi, yoksa hiçbiri mi?
3. @thm:cop-perpendicular teoreminin ispatında $P$ noktasını seçmeden önce neden $m_1 \ne m_2$ olmasına ihtiyacımız var?
:::
