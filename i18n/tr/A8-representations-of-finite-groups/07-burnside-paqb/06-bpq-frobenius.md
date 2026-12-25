---
title: "Frobenius grupları"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/06-bpq-frobenius.md
source_hash: "756cd938"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karakterler, grupların yapısı hakkında ikinci bir teoremi de ispatlar. $F_{20}$'de $x \mapsto ax$ dönüşümleri mertebesi $4$ olan bir $H$ alt grubu oluşturur ve $x \mapsto x + b$ ötelemeleri, $F_{20}$'nin geri kalanını $H$'nin eşlenikleriyle birlikte doldurur. Ötelemeler bir normal alt grup oluşturur. Frobenius 1901'de, bir alt grubun eşlenikleri yalnızca $1$'de kesiştiğinde bunun her zaman olduğunu ispatladı [@frobenius1901].

## Tanım

::: definition def:bpq-frobenius-group (Frobenius grubu)
$1 \ne H \ne G$ olan ve $g \notin H$ olan her $g \in G$ için $H \cap gHg^{-1} = 1$ koşulunu sağlayan bir $H$ alt grubu bulunan sonlu bir $G$ grubuna **Frobenius grubu** (Frobenius group) denir. $H$ alt grubuna **Frobenius tümleyeni** (Frobenius complement) denir. Şu kümeye ise
$$ N = \Bigl(G \setminus \bigcup_{g \in G} gHg^{-1}\Bigr) \cup \{1\} $$
**Frobenius çekirdeği** (Frobenius kernel) denir.
:::

::: lean def:bpq-frobenius-group
:::

Frobenius grupları etkilerden gelir. $G$, $|X| > 1$ olan bir $X$ kümesi üzerinde geçişli olarak etki etsin; $1$'den farklı hiçbir eleman iki noktayı sabit bırakmasın ve $1$'den farklı en az bir eleman bir noktayı sabit bıraksın. $H$, $x \in X$'in sabitleyeni olsun. $g \notin H$ için $gHg^{-1}$ grubu $gx \ne x$ noktasının sabitleyenidir. Demek ki $H \cap gHg^{-1}$ iki noktayı sabit bırakır ve $1$'dir. O zaman $G$ bir Frobenius grubudur ve $N$, $1$'den ve hiçbir noktayı sabit bırakmayan elemanlardan oluşur.

1. $H = \langle (1\ 2) \rangle$ ile, üç nokta üzerinde $S_3$. Çekirdek $A_3$'tür.
2. $H = \langle (1\ 2\ 3) \rangle$ ile, dört nokta üzerinde $A_4$. Bir $3$-devir tek bir noktayı sabit bırakır, $(1\ 2)(3\ 4)$ ise hiçbir noktayı sabit bırakmaz. Çekirdek $V_4$'tür.
3. $a$, $\mathbb{F}_q^\times$'in bir $A \ne 1$ alt grubunda olmak üzere, sonlu bir $\mathbb{F}_q$ cisminin $x \mapsto ax + b$ dönüşümleri. $a \ne 1$ olan bir dönüşüm tek bir noktayı, $b/(1 - a)$'yı sabit bırakır; $b \ne 0$ olan bir öteleme hiçbir noktayı sabit bırakmaz. Demek ki $H = \{x \mapsto ax\}$'tir ve çekirdek, ötelemelerin grubudur. $q = 5$ ve $A = \mathbb{F}_5^\times$ için bu grup $F_{20}$'dir.

@fig:bpq-frobenius $F_{20}$'yi gösterir. @fig:bpq-a4 $A_4$'ü bir dörtyüzlünün dönmeleri olarak gösterir. Orada $H$, bir köşeden geçen eksen etrafında döndürür; çekirdek ise $1$'den ve karşılıklı ayrıtların orta noktalarından geçen üç eksen etrafındaki yarım dönüşlerden oluşur.

::: figure fig:bpq-frobenius {fig=a8-bpq-frobenius width=0.95}
$\mathbb{Z}/5$ üzerinde etki eden $F_{20}$ grubu. Solda: beş noktanın beşgeni; oklar $H$'nin, $0$'ı sabit bırakan $x \mapsto 2x$ dönüşümünü gösterir. $H$'nin her eşleniği tek bir noktayı sabit bırakır, ötelemeler ise hiçbir noktayı sabit bırakmaz. Sağda: $20$ eleman; $1$, $H$'nin beş eşleniğinin her birinin $1$'den farklı $3$ elemanı ve $1$'den farklı $4$ öteleme olarak ayrılmıştır. Ötelemeler, $1$ ile birlikte, mertebesi $5$ olan $N$ çekirdeğini oluşturur.
:::

::: figure fig:bpq-a4 {fig=a8-bpq-a4 width=0.7}
Düzgün bir dörtyüzlünün dönmeleri olarak $A_4$ grubu. Mertebesi $3$ olan $H$ tümleyeni, tepedeki köşeden ve karşısındaki yüzün merkezinden geçen eksen etrafında döndürür. $V_4$ çekirdeği, $1$'den ve karşılıklı ayrıtların orta noktalarından geçen eksenler etrafındaki üç yarım dönüşten oluşur.
:::

## Çekirdeği sayma

$G$, tümleyeni $H$ ve çekirdeği $N$ olan bir Frobenius grubu olsun ve $n = [G : H]$ alalım. $g \notin H$ ise $gHg^{-1} \cap H = 1 \ne H$ olur, dolayısıyla $g$, $H$'yi normalleştirmez. Demek ki $N_G(H) = H$'dir ve $H$'nin $n$ eşleniği vardır. Bunların farklı ikisi, $xHx^{-1} \ne yHy^{-1}$, yalnızca $1$'de kesişir, çünkü $y^{-1}x \notin H$'dir. Demek ki eşlenikler $1$'den farklı $n(|H| - 1)$ eleman içerir ve
$$ |N| = |G| - n(|H| - 1) = n . $$
Demek ki $|N||H| = |G|$ ve $N \cap H = 1$ olur. Ama $N$'nin çarpma altında kapalı olduğu açık değildir.

::: theorem thm:bpq-frobenius-kernel (Frobenius teoremi) {lean="none: Frobenius's theorem on the kernel is not in Mathlib, and its proof by characters is long and left to a later pass"}
Tümleyeni $H$ olan bir $G$ Frobenius grubunun $N$ çekirdeği bir normal alt gruptur ve $G = NH$ ile $N \cap H = 1$ olur.
:::

::: proof
Önce $\beta$, $H$ üzerinde bir sınıf fonksiyonu olsun ve $\operatorname{Ind}_H^G\beta$'yı @def:indr-induced-character ile hesaplayın. $h \ne 1$ olan bir $h \in H$ alın. $x^{-1}hx \in H$ ise $x^{-1}hx \in H \cap x^{-1}Hx$ olur ve bu eleman $1$ değildir, dolayısıyla $x \in H$ olur. Demek ki toplam $x \in H$ üzerinden alınır, her birinin terimi $\beta(h)$'dir ve $\operatorname{Ind}_H^G\beta(h) = \beta(h)$ olur. $N$'nin $1$'den farklı bir $g$ elemanının $H$'de hiçbir eşleniği yoktur, dolayısıyla $\operatorname{Ind}_H^G\beta(g) = 0$ olur.

$\psi \in \operatorname{Irr}(H)$ olsun ve şunu alın:
$$ \theta = \operatorname{Ind}_H^G\bigl(\psi - \psi(1)1_H\bigr) + \psi(1)1_G . $$
Bu, @thm:indr-induced-character gereğince karakterlerin bir farkıdır. $1$'de $n \cdot 0 + \psi(1) = \psi(1)$ değerini alır. $h \ne 1$ olan $h \in H$'de $\psi(h) - \psi(1) + \psi(1) = \psi(h)$ değerini alır. $N$ üzerinde $\psi(1)$ değerini alır. $1$'den farklı her eleman ya $N$'dedir ya da $H$'nin tek bir eşleniğindedir. $N$ üzerinde $|\theta|^2$'nin toplamı $n\psi(1)^2$'dir. $H$'nin, $1$ dışarıda bırakılmış her eşleniği üzerinde bu toplam $|H| - \psi(1)^2$'dir, çünkü $\langle \psi, \psi \rangle = 1$'dir. Demek ki
$$ \sum_{g \in G} |\theta(g)|^2 = n\psi(1)^2 + n\bigl(|H| - \psi(1)^2\bigr) = |G| , $$
ve $\langle \theta, \theta \rangle = 1$ olur. $\theta(1) > 0$ olduğundan $\theta$, @prop:chor-virtual-irreducible gereğince indirgenemezdir. Ona $\theta_\psi$ diyelim.

$K$, $\theta_\psi$'lerin çekirdeklerinin kesişimi olsun; bu, @prop:ctab-kernel gereğince bir normal alt gruptur. Her $\theta_\psi$, $N$ üzerinde $\theta_\psi(1)$'dir, dolayısıyla $N \subseteq K$ olur. $g \notin N$ olsun; o zaman $g$, $h \ne 1$ olan bir $h \in H$ ile eşleniktir. Bütün $\psi \in \operatorname{Irr}(H)$ için $\psi(h) = \psi(1)$ olsaydı $H$'nin tablosunda $h$'nin ve $1$'in sütunları $\sum_\psi \psi(1)\psi(h) = |H| \ne 0$ verirdi; bu, @thm:ctab-column-orthogonality ile çelişir. Demek ki en az bir $\psi$ için $\theta_\psi(h) \ne \theta_\psi(1)$'dir ve $g \notin K$ olur. Demek ki $N = K$'dir. Son olarak $N \cap H = 1$ olduğundan $|NH| = |N||H| = |G|$, dolayısıyla $G = NH$ olur.
:::

Demek ki **Frobenius çekirdeği**, tümleyeni $H$ olan bir normal alt gruptur. $F_{20}$ için $\psi$, $H \cong C_4$'ün $\psi(x \mapsto 2x) = i$ olan karakteri olsun. Büyüklükleri $1, 4, 5, 5, 5$ olan $1$, $x + 1$, $4x$, $2x$ ve $3x$ sınıflarında $\theta_\psi$ karakteri $1, 1, -1, i, -i$ değerlerini alır. Normu $(1 + 4 + 5 + 5 + 5)/20 = 1$'dir. Bu, Bölüm 5'in $\chi_1$ doğrusal karakteridir ve çekirdeği ötelemelerin grubudur.

$\theta_\psi$ karakterleri $N$ üzerinde $\psi(1)$'dir, dolayısıyla $G/N \cong H$'den gelirler. $G$'nin öteki karakterleri daha çok çalışma ister. $\mathbb{F}_7$'nin $a \in \{1, 2, 4\}$ olan $x \mapsto ax + b$ dönüşümlerini alın; bu, mertebesi $21$ olan ve $|H| = 3$ olan bir Frobenius grubudur. $H$'nin $7$ eşleniği $1$'den farklı $7 \cdot 2 = 14$ eleman, çekirdek ise geri kalan $21 - 14 = 7$ elemanı içerir. Grubun $5$ sınıfı vardır: $\{1\}$, her birinde $3$ öteleme bulunan iki sınıf, $a = 2$ olan $7$ dönüşüm ve $a = 4$ olan $7$ dönüşüm. Üç $\theta_\psi$ doğrusaldır. Öteki iki karakterin derecelerinin karelerinin toplamı $21 - 3 = 18$'dir ve @thm:bpq-degree-divides gereğince her derece $21$'i böler. Demek ki ikisinin de derecesi $3$'tür.

İspat, $N$'nin iki elemanının çarpımının $N$'de olduğunu hiçbir yerde doğrudan göstermez. $N$'yi, karakterlerin çekirdeklerinin bir kesişimi olarak bulur. $H$'nin eşlenikleri üzerindeki koşul, $\theta_\psi$'nin normu yoluyla işe karışır. Frobenius teoreminin karakter kullanmayan hiçbir ispatı bilinmemektedir. Yalnızca grup teorisi kullanan ispatlar, çözülebilir bir tümleyen ya da mertebesi çift sayı olan bir tümleyen gibi özel durumları kapsar.

::: check chk:bpq-frobenius
1. $H$ bir yansıma tarafından üretilmek üzere, $D_5$'in bir Frobenius grubu olduğunu gösterin. Çekirdeği nedir?
2. Dört nokta üzerinde etki eden $S_4$, $H = S_3$ ile bir Frobenius grubu mudur?
3. $H = \langle (1\ 2\ 3) \rangle$ ile $A_4$ için, $\psi((1\ 2\ 3)) = \omega$ olduğunda $\theta_\psi$'yi hesaplayın.
:::
