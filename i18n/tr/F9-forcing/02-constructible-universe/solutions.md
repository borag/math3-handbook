---
title: Çözümler
source: content/F9-forcing/02-constructible-universe/solutions.md
source_hash: "fe353ea1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cstr-opening
1. “$x$ geçişkendir”: $\neg \exists y\, \exists z\ (z \in y \wedge y \in x \wedge z \notin x)$. Yalnızca $\{1\}$ için yanlıştır.
2. Formül, $x$'in boş kümeyi içerdiğini söyler. $\{1, 2\}$ kümesini seçer.
3. Hayır. $y, z \in A$ olmak üzere bütün $y \in z$ formülleri yanlıştır. $0$ ile $\{1\}$ kümesinin yerlerini değiştirirsek hiçbir doğruluk değeri değişmez. Bu yüzden bir formül ya her iki eleman için doğrudur ya da hiçbiri için doğru değildir.
:::

::: answer chk:cstr-definable
1. $\operatorname{Def}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\} = 2$ ve $\operatorname{Def}(2) = \{0, 1, \{1\}, 2\} = V_3$.
2. $\forall u\ \bigl(u \in v \leftrightarrow \forall w\ (w \in u \leftrightarrow \forall z\ z \notin w)\bigr)$. Üç niceleyicisi vardır.
3. Evet. $A$'nın sonlu bir alt kümesi, @prop:cstr-def-basic içindeki madde 3 gereğince $\operatorname{Def}(A)$ kümesindedir, tümleyeni de madde 2 gereğince oradadır.
4. Sonda. Ayırma, her bir $D(A, \varphi, a)$ kümesini tek tek verir. Yerine koyma, her $(\varphi, a)$ ikilisi için bir tane olan bu kümeleri bir kümede toplar.
:::

::: answer chk:cstr-levels
1. $\omega + 1$, $L_{\omega + 2}$ kümesindedir ve $L_{\omega + 1}$ kümesinde değildir. Bu yüzden $\{\omega + 1\}$, $L_{\omega + 2}$ kümesinin bir alt kümesidir ve $L_{\omega + 1}$ kümesinin alt kümesi değildir. $L_{\omega + 3}$ içinde ortaya çıkar. Aynı şekilde $\omega \in L_{\omega + 1}$ olması $\{\omega\} \in L_{\omega + 2}$ verir ve $\{\{\omega\}\}$, $L_{\omega + 3}$ içinde ortaya çıkar.
2. @prop:cstr-levels içindeki madde 4 gereğince $|L_{\omega + 1}| = |\omega + 1| = \aleph_0$. Bütün asal sayıların kümesi aritmetiktir, bu yüzden @prop:cstr-arithmetical gereğince $L_{\omega + 1}$ kümesindedir.
3. Hayır. $V_\omega$'nın her alt kümesi, $x$ elemanlarının $\{x\}$ kümelerinin birleşimidir ve bunlar $\operatorname{Def}(V_\omega)$ kümesindedir.
4. $\kappa$'dan $\alpha$ üzerine birebir örten bir fonksiyonu, $\kappa \times \kappa$'dan $\kappa$ üzerine birebir örten bir fonksiyonu ve $\omega$'dan kodlar üzerine örten bir fonksiyonu sabitler. Sonlu sayıda boş olmayan küme için, mantık kuralları gereğince her birinden bir eleman seçebiliriz. Bundan sonra her $f_\beta$, önceki fonksiyonlardan bir kuralla hesaplanır.
:::

::: answer chk:cstr-zf
1. $\{a\}$ ve $\{a, b\}$, $L_\alpha$'nın sonlu alt kümeleridir, bu yüzden $L_{\alpha + 1}$ kümesindedirler. $(a, b) = \{\{a\}, \{a, b\}\}$ ikilisi $L_{\alpha + 1}$ kümesinin sonlu bir alt kümesidir, bu yüzden $L_{\alpha + 2}$ kümesindedir.
2. Bu küme $\{x \in \mathcal{P}(A) : x \in \mathbf{L}\}$ kümesidir, bu yüzden $\mathbf{V}$ içinde ayırma gereğince vardır. $\mathcal{P}(A)$ kümesine ancak ve ancak $A$'nın her alt kümesi inşa edilebilir ise eşittir. Sonlu $A$ için bu doğrudur. Sonsuz $A$ için doğru olmayabilir.
3. $\beta_1$'e giden adım, $L_{\beta_0}$ kümesinin elemanları için tanıklar verir. Ama $L_{\beta_1}$ kümesinin yeni elemanları vardır ve bunların tanıkları $L_{\beta_1}$ dışında olabilir. Sonsuz sayıda adımdan sonra birleşimin her elemanı bir $n$ adımında oradaydı ve tanığı $n + 1$ adımında geldi.
4. Çiftleme, birleşim ve sonsuzluk doğrudur. $a, b \in L_{\omega + n}$ için ikili $L_{\omega + n + 1}$ kümesindedir, $\bigcup a$ da öyledir. Yerine koyma yanlıştır: “$y = \omega + n$”, $\omega$'dan $y$'ye sayan sonlu bir fonksiyonla $L_{\omega + \omega}$ içinde ifade edilebilir. $n \in \omega$ için değerler, $L_{\omega + \omega}$ kümesinin aynı elemanında bulunmaz, çünkü $L_{\omega + \omega}$ kümesinin her elemanı bir $L_{\omega + n}$ kümesinin alt kümesidir. Kuvvet kümesi de yanlıştır. @prop:cstr-levels içindeki madde 4'ün tarifi, her $n \ge 1$ için $\omega$'dan $L_{\omega + n}$ üzerine örten bir $f_n$ fonksiyonu verir. $L_{\omega + n}$ üzerindeki doğruluk, @prop:cstr-arithmetical içindeki $\mathrm{Tr}$ için olduğu gibi, birkaç aşama sonra bulunur. Bu yüzden $f_n \in L_{\omega + \omega}$. O hâlde $d_n = \{k \in \omega : k \notin f_n(k)\}$ kümesi $L_{\omega + \omega}$ kümesindedir ve $L_{\omega + n}$ kümesinde değildir. Bu yüzden $L_{\omega + \omega}$ kümesinin hiçbir elemanı, $\omega$'nın $L_{\omega + \omega}$ kümesinde olan bütün alt kümelerini içermez.
:::

::: answer chk:cstr-minimal
1. @thm:cstr-minimal gereğince $\mathbf{L}$, hem $N_1$'in hem de $N_2$'nin alt kümesidir.
2. $\mathbf{L}^M = L_\delta$. Bu, ZF'nin bir modelidir: @thm:cstr-zf teoreminin ispatı $\varphi^{\mathbf{L}}$ önermesini ZF'nin aksiyomlarından türetir ve bunlar $M$ içinde doğrudur. Bu yüzden $\varphi^{\mathbf{L}}$, $M$ içinde doğrudur ve bu, $\varphi$'nin $L_\delta$ içinde doğru olduğunu söyler.
3. $L_\alpha \in N$ olması için $\alpha \in N$ olması gerekir. $N$'nin ordinalleri yalnızca $\delta$'nın altındaki ordinaller ise yalnızca $L_\delta \subseteq N$ elde ederiz.
4. $\mathbf{L}$ içinde cümle, inşa $\mathbf{L}$ içinde yapıldığında elde edilen aşamalardan söz eder. Bunların aynı aşamalar olduğunu ispatlamamız gerekir. $\mathbf{HOD}$ için bu türden cümle yanlış olabilir (@exr:cstr-hod-hod).
:::

::: answer chk:cstr-recognition
1. Hayır, iki durumda da. $\sigma$ geçişken bir $M$ kümesinde doğruysa $M \cap \mathbf{Ord}$ bir limit ordinaldir. Burada ise $\omega + 1$ ve $\omega_1 + 1$'dir.
2. $\delta$ bir limit ordinaldir ve $L_\delta \subseteq M$. Bir $x \in M$, $\alpha \in M$ olan hiçbir $L_\alpha$ kümesinde değildir, bu yüzden $L_\delta \ne M$.
3. @lem:cstr-reflection içinde, sayılabilir çokluktaki $\beta_n < \kappa$ ordinallerinin supremumunun $\kappa$'nın altında olmasına ihtiyacımız vardır. $\kappa = \omega$ için bu yanlıştır. Sonsuzluk aksiyomu da $\kappa > \omega$ olmasını gerektirir.
4. ZF'nin, belki kuvvet kümesi aksiyomu dışında, bütün aksiyomları $L_\kappa$ içinde doğrudur. $\kappa = \omega_1$ ve $\mathbf{V} = \mathbf{L}$ için kuvvet kümesi aksiyomu orada yanlıştır (@ex:cstr-omega-one).
:::

::: answer chk:cstr-relative
1. Her ikisi de $\mathbf{L}$'dir. $\omega$ ve $\{\omega, 5\}$ kümeleri $\mathbf{L}$'dedir ve $\mathbf{L}$ bir iç modeldir. Bu yüzden $\mathbf{L}[\omega]$ ve $\mathbf{L}(\{\omega, 5\})$ sınıflarını içerir ve her iç model tarafından içerilir.
2. $\mathbf{L}[x]$ bir iç modeldir ve $y \cap \mathbf{L}[x] = y \in \mathbf{L}[x]$. Şimdi @thm:cstr-l-of-a teoreminin madde 1'ini $A = y$ için kullanın.
3. $z = \{2n : n \in x\} \cup \{2n + 1 : n \in y\}$. Her iki küme de $\mathbf{L}[z]$ içinde $z$'den hesaplanabilir.
4. $N$, $\omega$'nın bütün alt kümelerini içeren bir iç model olsun. O zaman $\omega$'nın $N$ içindeki kuvvet kümesi $\mathbb{R}$'dir, bu yüzden $\mathbb{R} \in N$ ve $\mathbf{L}(\mathbb{R}) \subseteq N$. Öbür yönde, $\mathbb{R}$'yi eleman olarak içeren her iç model onun elemanlarını da içerir. En küçüğü $\mathbf{L}(\mathbb{R})$'dir.
:::

::: answer chk:cstr-hod
1. Asal sayıların kümesi, “$x$ bütün asal sayıların kümesidir” koşulunu sağlayan biricik $x$ kümesidir. Bu yüzden, parametresiz olarak @lem:cstr-od-meaning gereğince, $\mathrm{OD}$'dedir. Elemanları doğal sayılardır, bu yüzden bunlar $\mathbf{HOD}$'dadır.
2. $x = E(\xi)$ ve $y = E(\eta)$ olsun. O zaman $\{x, y\}$, $z = \{E(\xi), E(\eta)\}$ koşulunu sağlayan biricik $z$ kümesidir ve aynı yol birleşim için de işler. $x$'in elemanlarının $\mathrm{OD}$'de olması gerekmez. $\mathbb{R}$ kümesi $\mathrm{OD}$'dedir ve bir gerçek sayının adı olmayabilir.
3. Maksimumlar 2, 2, 1, 2 ve 1'dir. Bu yüzden sıralama $(1, 1) < (0, 0, 1) < (2) < (0, 2) < (2, 0)$ olur.
4. Bir şema olan yansıma ilkesini kullanır. Bütün formüller için tek bir teorem, değişken bir $\varphi$ için “$\varphi$, $\mathbf{V}$ içinde doğrudur” demek zorunda kalırdı ve bu ifade edilemez.
:::

::: answer chk:cstr-computing
1. Atomik formüller $\{00, 11\}$ ve $\{01, 10\}$ hücrelerini verir; burada 0 ve 1 iki elemanın yerine geçer. Her ikiliden, bir bileşenin değiştirilmesi her iki hücreye de ulaşır. Bu yüzden hiçbir hücre bölünmez ve sonda iki hücre vardır. $00$ ve $11$ ikilileri aynı hücrededir, bu yüzden tek bir blok vardır ve yalnızca $\emptyset$ ile $A$ parametresiz tanımlanabilir.
2. İki: eşit elemanların ikilileri ve farklı elemanların ikilileri.
3. $k = 1$ için $x = x$ ve $x \in x$ atomik formülleri iki elemanı ayırmaz ve “bir $x$ vardır” tek hücreye ulaşır. Bu yüzden algoritma yalnızca $\emptyset$ ile $A$'yı bulur. Bir değişken yeterli değildir.
4. $\{1\}$ için formülün değillemesi: $\neg (\exists y\ y \in x \wedge \exists y\ x \in y)$.
:::

## Alıştırmalar

::: solution exr:cstr-one-element
Her iki kümenin de tek bir elemanı vardır. Bu yüzden $\exists y\, \forall z\ (z \in x \leftrightarrow z = y)$ böyle bir formüldür. $0$ kümesinin hiç elemanı yoktur, $2$'nin ise iki elemanı vardır.
:::

::: solution exr:cstr-l-five
$L_3 = V_3$ olur ve bu kümenin 4 elemanı vardır. $L_3$ sonludur, bu yüzden @prop:cstr-def-finite gereğince $L_4 = \mathcal{P}(L_3)$ kümesinin $2^4 = 16$ elemanı, $L_5 = \mathcal{P}(L_4)$ kümesinin $2^{16} = 65\,536$ elemanı vardır. $L_4 \subseteq L_5$ olduğundan $65\,536 - 16 = 65\,520$ yeni küme vardır.
:::

::: solution exr:cstr-omega-singleton
$\beta = \omega + 2$. @prop:cstr-levels içindeki madde 2 gereğince $\omega \in L_{\omega + 1}$ ve $\omega \notin L_\omega$. Bu yüzden $\{\omega\}$, $L_{\omega + 1}$ kümesinin sonlu bir alt kümesidir ve $L_{\omega + 2}$ kümesindedir. $L_{\omega + 1}$ kümesinin bir elemanı $L_\omega$'nın bir alt kümesidir ve $\{\omega\}$ böyle bir küme değildir.
:::

::: solution exr:cstr-finite-subsets
İlk iddia, $A = L_\alpha$ için @prop:cstr-def-basic içindeki madde 3'tür: elemanlar parametre olarak alındığında $x_0 = x_1 \vee \dots \vee x_0 = x_n$ formülü kümeyi tanımlar. Bir $\lambda$ limiti için $F \subseteq L_\lambda$ sonlu olsun. Her eleman, $\alpha < \lambda$ olan bir $L_\alpha$ kümesindedir. $\alpha$, bu sonlu sayıdaki ordinalin en büyüğü olsun. O zaman $F \subseteq L_\alpha$, bu yüzden $F \in L_{\alpha + 1} \subseteq L_\lambda$.
:::

::: solution exr:cstr-stage-element
1. $x_0 = x_0$ formülü $L_\alpha$ üzerinde $L_\alpha$'yı tanımlar, bu yüzden $L_\alpha \in L_{\alpha + 1}$. Hiçbir küme kendisinin elemanı değildir. @prop:cstr-levels içindeki madde 3 gereğince $L_\alpha \subseteq V_\alpha$, bu yüzden rankı en çok $\alpha$'dır. $\alpha \subseteq L_\alpha$ olduğundan rankı en az $\alpha$'dır.
2. $b$ parametresiyle $x_0 \ne x_1$ formülü kümeyi tanımlar, bu yüzden küme $L_{\alpha + 1}$ kümesindedir. Rankının hâlâ $\alpha$ olduğunu gösterelim. $\alpha$ bir limit ise $L_\alpha \setminus \{b\}$ içindeki ordinaller $\alpha$'da sınırsızdır. $\alpha = \gamma + 1$ ise $\gamma$ ve $L_\gamma$, $L_\alpha$'dadır ve her ikisinin de rankı $\gamma$'dır. Bunlar farklıdır, çünkü $\gamma$ sonsuzdur ve $\{1\} \in L_\gamma$ bir ordinal değildir. Bunlardan biri $b$ değildir. Bu yüzden rank $\alpha$'dır. $L_\alpha \subseteq V_\alpha$ kümesinin bütün elemanlarının rankı $\alpha$'nın altındadır, bu yüzden küme yenidir. Farklı $b$'ler farklı kümeler verir. Bu yüzden en az $|L_\alpha| = |\alpha|$ ve en çok $|L_{\alpha + 1}| = |\alpha|$ yeni küme vardır. Sayı $|\alpha|$'dır.
:::

::: solution exr:cstr-rank
1. $\alpha$, $x$'in inşa mertebesi olsun. O zaman $x \subseteq L_\alpha \subseteq V_\alpha$, bu yüzden $x$'in rankı en çok $\alpha$'dır.
2. @prop:cstr-arithmetical içindeki $\mathrm{Tr}$ kümesi $\omega$'nın sonsuz bir alt kümesidir, bu yüzden rankı $\omega$'dır. $L_{\omega + 2}$ kümesindedir ve $L_{\omega + 1}$ kümesinde değildir, bu yüzden mertebesi $\omega + 1$'dir.
3. $L_{\gamma + 1}$ kümesi sayılabilirdir. $\omega$'nın, her birinin rankı $\omega$ olan sayılamaz çoklukta sonsuz alt kümesi vardır ve $\mathbf{V} = \mathbf{L}$ gereğince hepsi inşa edilebilirdir. Bu yüzden bunlardan biri $L_{\gamma + 1}$ kümesinde değildir ve inşa mertebesi $\gamma$'dan büyüktür.
:::

::: solution exr:cstr-h-omega-one
$\mathbf{V} = \mathbf{L}$ olduğundan seçim aksiyomu doğrudur (@cor:cstr-v-equals-l) ve $\omega_1$ düzenlidir.

*$L_{\omega_1} \subseteq H(\omega_1)$.* Sayılabilir sonsuz bir $\alpha$ için $x \in L_\alpha$ olsun. $L_\alpha$ kümesi geçişken ve sayılabilirdir ve $\operatorname{TC}(x) \subseteq L_\alpha$. Bu yüzden $\operatorname{TC}(x)$ sayılabilirdir.

*$H(\omega_1) \subseteq L_{\omega_1}$.* $x \in H(\omega_1)$ ve $T = \{x\} \cup \operatorname{TC}(x)$ olsun. Bu, sayılabilir geçişken bir kümedir. $\mathbf{V} = \mathbf{L}$ ve @prop:cstr-l-kappa içindeki madde 1 gereğince, $x \in L_\delta$ olan ve $\sigma$'nın $L_\delta$ içinde doğru olduğu bir $\delta$ limiti vardır. O zaman $T \subseteq L_\delta$. @thm:lsk-downward gereğince $T \subseteq X$ ve $(X, \in) \preccurlyeq (L_\delta, \in)$ olan sayılabilir bir $X$ vardır. $\pi$, $X$'in çöküşü ve $M$ onun görüntüsü olsun. $\sigma$ cümlesi $X$ içinde doğrudur, bu yüzden $M$ içinde doğrudur ve $M$ geçişkendir. @thm:cstr-recognition gereğince, bir $\gamma$ limit ordinali için $M = L_\gamma$. $M$ sayılabilir olduğundan $\gamma$ sayılabilirdir. $T$ kümesi $X$'in geçişken bir alt kümesidir, bu yüzden $\pi$ onun elemanlarını yerinden oynatmaz (@lem:absm-collapse). Bu yüzden $x = \pi(x) \in L_\gamma \subseteq L_{\omega_1}$.
:::

::: solution exr:cstr-l-of-a-cap
Her iki hiyerarşi de $\emptyset$ ile başlar ve limitlerde her ikisi de birleşim alır. $X = L_\alpha[A] = L_\alpha[B]$ olsun. $X \subseteq \mathbf{L}[A]$ olduğundan $A \cap X = A \cap \mathbf{L}[A] \cap X = B \cap X$ olur. Bu yüzden $(X, \in, A \cap X)$ ve $(X, \in, B \cap X)$ yapıları aynıdır ve $L_{\alpha + 1}[A] = \operatorname{Def}_A(X) = \operatorname{Def}_B(X) = L_{\alpha + 1}[B]$.

$x \notin \mathbf{L}$ olmak üzere $A = \{x\}$ olsun. $L_\alpha[A] = L_\alpha$ olduğunu tümevarımla gösterelim. Bu $\alpha$ için geçerliyse $A \cap L_\alpha = \emptyset$ olur, çünkü $x$, $\mathbf{L}$'de değildir. Bu yüzden yeni bağıntı işareti her yerde yanlıştır ve hiçbir tanımlanabilir küme eklemez. Bu, $L_{\alpha + 1}[A] = L_{\alpha + 1}$ verir. Bu yüzden $\mathbf{L}[\{x\}] = \mathbf{L}$. $x$ kümesi bir aşamanın elemanı değildir ve bu yüzden formüller onu hiç fark etmez.
:::

::: solution exr:cstr-l-singleton
$\mathbf{L}(\{x\})$, $\{x\}$ kümesini içeren bir iç modeldir ve geçişkendir. Bu yüzden $x$'i içerir ve $x \cap \mathbf{L}(\{x\}) = x$. @thm:cstr-l-of-a teoreminin madde 1'i gereğince $\mathbf{L}[x] \subseteq \mathbf{L}(\{x\})$. Öbür yönde, $\mathbf{L}[x]$, $x$'i içeren bir iç modeldir, bu yüzden $\{x\}$ kümesini içerir. Teoremin madde 2'si gereğince $\mathbf{L}(\{x\}) \subseteq \mathbf{L}[x]$. İki sınıf eşittir ve seçim aksiyomu $\mathbf{L}[x]$ içinde doğrudur, bu yüzden $\mathbf{L}(\{x\})$ içinde de doğrudur.
:::

::: solution exr:cstr-v-l-hod
*Birinci ispat.* @thm:cstr-hod gereğince $\mathbf{HOD}$ bir iç modeldir. Bu yüzden $\mathbf{V} = \mathbf{L} \subseteq \mathbf{HOD}$.

*İkinci ispat.* $\alpha$ üzerinde tümevarımla $L_\alpha \subseteq \mathrm{OD}$ olduğunu gösterelim. $0$ için ve limitler için bu açıktır. $x \in L_{\alpha + 1}$ olsun; yani bir $\varphi = d(n)$ kodu ve değerleri $a_1, \dots, a_k \in L_\alpha$ olan bir $a$ ataması için $x = D(L_\alpha, \varphi, a)$ olsun. Tümevarım gereğince bir $\xi_i$ ordinali için $a_i = E(\xi_i)$. Bu yüzden $x$, $z = D(L_\alpha, d(n), (E(\xi_1), \dots, E(\xi_k)))$ koşulunu sağlayan biricik $z$ kümesidir. Bu, $x$'i $\alpha, n, \xi_1, \dots, \xi_k$ ordinalleriyle adlandırır, bu yüzden @lem:cstr-od-meaning gereğince $x \in \mathrm{OD}$. Bu yüzden $\mathbf{L} \subseteq \mathrm{OD}$. $\mathbf{V} = \mathbf{L}$ ise her küme ve onun geçişken kapanışının her elemanı $\mathrm{OD}$'dedir ve $\mathbf{HOD} = \mathbf{V}$.
:::

::: solution exr:cstr-v-omega
1. $V_\omega = L_\omega$ eşitliği @prop:cstr-levels içindeki madde 3'tür. $V_{\omega + 1}$ kümesi $\omega$'nın bütün alt kümelerini içerir, bu yüzden sayılamazdır, $L_{\omega + 1}$ ise sayılabilirdir. $\mathrm{Tr}$ kümesi $V_{\omega + 1}$ kümesindedir ve $L_{\omega + 1}$ kümesinde değildir.
2. $\alpha > \omega$ olduğundan $\mathcal{P}(\omega) \subseteq V_{\omega + 1} \subseteq V_\alpha = L_\alpha$ olur. Bu yüzden $2^{\aleph_0} \le |L_\alpha| = |\alpha|$.
3. $\alpha_0 = \gamma + 1$ olsun. $\mathbf{V} = \mathbf{L}$ gereğince $V_{\alpha_n}$ kümesinin her elemanı bir aşamadadır ve yerine koyma gereğince $V_{\alpha_n} \subseteq L_{\alpha_{n + 1}}$ olan bir $\alpha_{n + 1} > \alpha_n$ ordinali vardır. En küçüğünü alın. $\alpha = \sup_n \alpha_n$ olsun. O zaman $V_\alpha = \bigcup_n V_{\alpha_n} \subseteq \bigcup_n L_{\alpha_{n + 1}} = L_\alpha \subseteq V_\alpha$.
:::

::: solution exr:cstr-new-reals
1. Çift sayıların kümesi $L_{\omega + 1}$ kümesindedir ve $L_\omega$ kümesinde değildir, bu yüzden $\omega \in Z$. $\mathrm{Tr}$ kümesi $L_{\omega + 2}$ kümesindedir ve $L_{\omega + 1}$ kümesinde değildir, bu yüzden $\omega + 1 \in Z$.
2. $\mathbf{L}$ içinde $\mathbf{V} = \mathbf{L}$ cümlesi doğrudur. Bu yüzden @exr:cstr-h-omega-one, $\mathbf{L}$ içinde okunduğunda, $\omega$'nın $\mathbf{L}$'deki her alt kümesinin $\beta = \omega_1^{\mathbf{L}} = \omega_1$ için $L_\beta$ kümesinde olduğunu söyler. $Z$'nin sayılabilir olduğunu varsayalım. $\omega_1$ düzenli olduğundan, $\gamma > \omega$ ve $Z \subseteq \gamma$ olan bir $\gamma < \omega_1$ vardır. O zaman $\gamma + 1$'den $\omega_1$'e kadar hiçbir aşama $\omega$'nın yeni bir alt kümesini almaz, bu yüzden $\mathcal{P}(\omega) \cap \mathbf{L} \subseteq L_\gamma$. Şimdi $\gamma < \omega_1^{\mathbf{L}}$, bu yüzden $\gamma$, $\mathbf{L}$ içinde sayılabilirdir. $\mathbf{L}$ içinde @prop:cstr-levels önermesinin madde 4'ü gereğince $L_\gamma$ da $\mathbf{L}$ içinde sayılabilirdir. Bu yüzden $\mathbf{L}$ içinde $\omega$'nın kuvvet kümesi sayılabilirdir. Bu, $\mathbf{L}$ içindeki Cantor teoremiyle çelişir.
:::

::: solution exr:cstr-quantifiers
| niceleyici sayısı | $V_3$'ün alt kümeleri | kaç tane |
|---|---|---|
| 0 | $\emptyset$, $V_3$ | 2 |
| 1 | $\{0\}$, $\{1\}$, $\{0, 1\}$, $\{\{1\}, 2\}$, $\{1, \{1\}, 2\}$, $\{0, \{1\}, 2\}$ | 6 |
| 2 | $\{\{1\}\}$, $\{2\}$, $\{0, \{1\}\}$, $\{0, 2\}$, $\{1, \{1\}\}$, $\{1, 2\}$, $\{0, 1, \{1\}\}$, $\{0, 1, 2\}$ | 8 |

Bir küme ile tümleyeni aynı satırdadır. İlk iki satırı elle, ikililerin hücrelerinden elde ederiz: $\exists y\ x \in y$ formülü $\{0, 1\}$ kümesini, $\exists y\ y \in x$ formülü $\{1, \{1\}, 2\}$ kümesini verir. Üçüncü küme $\{x : x \text{ için, ilişkili olmadığı bir eleman vardır: } y \ne x\} = \{0, \{1\}, 2\}$ kümesidir. Bu üç kümenin ve $V_3$'ün birleşimleri, tümleyenlerle birlikte, ilk iki satırdaki sekiz kümedir. Kısım 2.1'deki formüllerin, öbür kümelerin her biri için en çok iki niceleyicisi vardır. `examples/F9/constructible` paketindeki `TestCensus` ve `TestShortFormulas` fonksiyonları tabloyu kontrol eder.
:::

::: solution exr:cstr-lean
```lean
import Mathlib.ModelTheory.Definability

open FirstOrder

example {L : Language} {M : Type*} [L.Structure M] [Finite M] (s : Set M) :
    (Set.univ : Set M).Definable₁ L s := by
  have single (a : M) : (Set.univ : Set M).Definable₁ L {a} :=
    ⟨(Language.Term.var 0).equal (Language.Constants.term (L.con ⟨a, trivial⟩)), by
      ext v; simp⟩
  induction s, Set.toFinite s using Set.Finite.induction_on with
  | empty => exact Set.definable_empty
  | insert _ _ ih => exact (single _).union ih
```

İlk adım, tek bir $a$ elemanı olan bir kümenin, $a$ parametresiyle $x_0 = a$ formülü ile tanımlanabilir olduğunu gösterir. Sonra sonlu $s$ kümesi üzerinde tümevarım kullanırız. Boş küme tanımlanabilirdir ve iki tanımlanabilir kümenin birleşimi tanımlanabilirdir. Bu, @prop:cstr-def-basic içindeki madde 3'ün ispatıdır.
:::

::: solution exr:cstr-inner-model-test
1. @prop:absm-axiom-tests önermesini kullanırız. Genişleme ve temel aksiyomları geçişken $N$ sınıfında doğrudur, ayırma da varsayım gereğince doğrudur. $N$, $\omega$'yı içerir, bu yüzden sonsuzluk doğrudur. Öbür aksiyomların her biri için, $N$'nin belirli elemanlarını içeren bir $y$ elemanına $N$ içinde ihtiyacımız vardır. Bunların $\mathbf{V}$ içinde bir $x$ kümesi oluşturması yeterlidir. O zaman $x \subseteq N$ ve bir $y \in N$ için $x \subseteq y$.
   - *Çiftleme:* $a, b \in N$ olmak üzere $x = \{a, b\}$.
   - *Birleşim:* $A \in N$ olmak üzere $x = \bigcup A$. $N$ geçişken olduğundan $x \subseteq N$.
   - *Kuvvet kümesi:* $x = \mathcal{P}(A) \cap N$.
   - *Yerine koyma:* $x$, formülün $A$'nın elemanları için verdiği $z \in N$ değerlerinin kümesidir. $\mathbf{V}$ içinde yerine koyma gereğince vardır.

   Bu yüzden $N$, bütün ordinalleri içeren ve ZF'yi sağlayan geçişken bir sınıftır.
2. $N$ bir iç model ve $x \subseteq N$ bir küme olsun. $\beta$, $x$'in bütün elemanlarının ranklarının üstünde bir ordinal olsun. @prop:absm-recursive-notions gereğince rank $N$ için mutlaktır. Bu yüzden $N$, kendisinin $V_\beta$ dediği kümeyi içerir ve bu küme $V_\beta \cap N$'dir. Bu, $N$'nin bir elemanıdır ve $x$ onun bir alt kümesidir.
:::

::: solution exr:cstr-dc
1. $N = \mathbf{L}(\mathbb{R})$ yazalım. $\mathbb{R}$ kümesi, $\omega$'nın $N$ içindeki kuvvet kümesidir, bu yüzden $N$ içinde parametresiz bir tanımı vardır. $s_\xi$, Kısım 2.8'deki gibi, ordinallerin $\xi$ numaralı sonlu dizisi olsun. $r \in \mathbb{R}$ için, $s_\xi = (\beta, n, \gamma_1, \dots, \gamma_k)$ ise ve $x$, $V_\beta \cap N$ kümesinin aşağıdakini sağlayan biricik elemanı ise $F(\xi, r) = x$ olsun:
$$ (V_\beta \cap N, \in) \models d(n)[x, r, \gamma_1, \dots, \gamma_k] . $$
   Bütün öbür durumlarda $F(\xi, r) = \emptyset$ olsun. @lem:cstr-od-meaning içindeki gibi, $N$ içinde yansıma şunu gösterir: $x$, parametreleri ordinaller ve bir gerçek sayı olan bir formülü $N$ içinde sağlayan, $N$'nin biricik elemanı ise $x$, $F$'nin bir değeridir.

   $\alpha$ üzerinde tümevarımla her $x \in L_\alpha(\mathbb{R})$ elemanının $F$'nin bir değeri olduğunu gösterelim. $\alpha = 0$ için $x$ kümesi $\mathbb{R}$, bir gerçek sayı ya da bir doğal sayıdır. Limitler açıktır. Değerleri $a_1, \dots, a_k$ olan $a$ için $x = D(L_\alpha(\mathbb{R}), d(n), a)$ olsun. Tümevarım gereğince $a_i = F(\xi_i, r_i)$. $p$, $\omega \times \omega$'dan $\omega$ üzerine tanımlanabilir, birebir örten bir fonksiyon olsun ve $r = \{p(i, m) : 1 \le i \le k,\ m \in r_i\}$ olsun. Bu gerçek sayı tek başına bütün $r_i$'leri geri verir. Bu yüzden $x$, $N$ içinde $\alpha, n, \xi_1, \dots, \xi_k$ ordinalleri ve $r$ gerçek sayısıyla adlandırılabilir, çünkü $L_\alpha(\mathbb{R})$ aşamaları $N$ için mutlaktır.
2. $x \in X$ ve $r \in \mathbb{R}$ olsun. $F(\xi, r) \in X$ ve $x \mathrel{R} F(\xi, r)$ olan bir $\xi$ varsa en küçüğünü alın ve $g(x, r) = F(\xi, r)$ olsun. Yoksa $g(x, r)$ tanımlı değildir. $g$ fonksiyonu $N$'dedir. Her $x \in X$ için $x \mathrel{R} y$ olan bir $y \in X$ vardır ve bir $\xi$ ile bir $r$ için $y = F(\xi, r)$. Bu yüzden her $x$ için, $g(x, r)$ tanımlı olacak şekilde bir $r$ vardır.

   $P$, $g(x, r)$'nin tanımlı olduğu $(x, r)$ ikililerinin kümesi olsun. Her $(x, r) \in P$ için $x' = g(x, r)$ olan bir $(x', r') \in P$ ikilisi vardır. $\mathbf{V}$ içinde bağımlı seçim gereğince, her $n$ için $x_{n + 1} = g(x_n, r_n)$ olacak şekilde $(x_n, r_n) \in P$ ikilileri vardır. $r = \{p(n, m) : m \in r_n\}$ kümesi bir gerçek sayıdır, bu yüzden $r \in N$. $N$ içinde $x_0$, $r$ ve $g$'den bir özyineleme yaparız: $r_n$'yi $r$'den okuruz ve $x_{n + 1} = g(x_n, r_n)$ olsun deriz. Bu yüzden $(x_n)$ dizisi $N$'dedir ve her $n$ için $x_n \mathrel{R} x_{n + 1}$. Seçimler $\mathbf{V}$ içinde yapılır ve bir gerçek sayı hepsini $N$'nin içine taşır.
:::

::: solution exr:cstr-goedel-operations
1. $\{(0, 1), (0, 2), (1, 2)\}$.
2. $E_2 = E(A \times A)$ olsun. Tersi $\{(v, u) \in A \times A : u \in v\}$ kümesidir. Önce $i < j$ durumunu alalım. $i > 1$ ise $A^{i-1} \times E_2$, $x_i \in x_j$ olan $(p, (x_i, x_j))$ ikililerinden oluşur ve $R$ onu $((p, x_i), x_j)$ ikililerinin kümesine dönüştürür. $i = 1$ ise $E_2$'yi olduğu gibi bırakırız. Şimdi elimizde, $q = (x_1, \dots, x_i)$ olmak üzere $(q, x_j)$ ikililerinden oluşan bir $X$ kümesi vardır. $Q(X \times A)$ kümesi, $(q, x_j) \in X$ ve $y \in A$ olmak üzere $((q, y), x_j)$ ikililerinden oluşur. Yani sonuncunun önüne yeni bir bileşen koyar. Bunu $j - i - 1$ kez yaparız. Sonra sağdan $A$ ile $n - j$ kez çarparız. $i > j$ için $E_2$'nin tersiyle başlarız ve $i$ ile $j$'nin rollerini değiştiririz.
3. $\varphi$'yi $\neg$, $\wedge$ ve $\exists$ ile yazabiliriz. $A$ geçişken olduğundan $x_i = x_j$ yerine $\neg \exists z\, \neg (z \in x_i \leftrightarrow z \in x_j)$ konabilir. Bağlı değişkenleri değiştirerek, $(x_1, \dots, x_n)$ hakkındaki bir formülün içindeki her niceleyicinin $x_{n + 1}$ değişkenini bağladığını varsayabiliriz. $[\varphi]_n \subseteq A^n$, $\varphi$'nin doğru olduğu sıralı çokluların kümesi olsun. O zaman $[x_i \in x_i]_n = \emptyset = A \setminus A$ ve öbür atomik formüller madde 2'dir. Ayrıca $[\neg \varphi]_n = A^n \setminus [\varphi]_n$ ve $[\varphi \wedge \psi]_n = [\varphi]_n \cap [\psi]_n$, burada $X \cap Y = X \setminus (X \setminus Y)$. Son olarak $[\exists x_{n + 1}\, \psi]_n = \operatorname{dom}([\psi]_{n + 1})$, çünkü $A^{n + 1}$ içindeki bir sıralı çoklu, $A^n$ içindeki bir sıralı çoklu ile $A$'nın bir elemanının ikilisidir.
4. $\varphi$, $p_1, \dots, p_k$ parametreleriyle bir $D \subseteq A$ kümesini tanımlasın. Onu, parametreler $x_1, \dots, x_k$ değişkenlerinin değerleri ve eleman $x_{k + 1}$ değişkeninin değeri olacak şekilde yazarız. $k = 0$ ise $D = [\varphi]_1$. $k \ge 1$ ise $\bar{p} = (p_1, \dots, p_k)$ sıralı çoklusu, bileşenlerinden $\{X, Y\}$ çiftleriyle elde edilir, $P = \{\bar{p}\} = \{\bar{p}, \bar{p}\}$ de öyle. $S = [\varphi]_{k + 1} \cap (P \times A)$ kümesi, $b \in D$ olan $(\bar{p}, b)$ ikililerinden oluşur. Bu yüzden $D = \operatorname{dom}(S^{-1})$.

Sekiz işlem bütün formüller için yeterlidir, çünkü bir formül sonlu sayıda adım türüyle kurulur. Her işlem bir $\Delta_0$ formülüyle verilir. Bu yüzden bu yol, bir doğruluk bağıntısı olmadan $\mathbf{L}$'ye götürür.
:::

::: solution exr:cstr-hod-hod
1. $\mathbf{L}$ için $x \in L_\alpha$ olan bir $x \in \mathbf{L}$ alırız ve $L_\alpha^{\mathbf{L}} = L_\alpha$ eşitliğini kullanırız. Yani $x \in \mathbf{L}$ olmasının nedeni, $\mathbf{L}$'nin de gördüğü bir olgudur. $x \in \mathbf{HOD}$ için neden bir addır: $x$, $V_\beta$'nın $(V_\beta, \in) \models \varphi[x, \bar{\gamma}]$ koşulunu sağlayan biricik elemanıdır. $V_\beta$ kümesinin $\mathbf{HOD}$'da olması gerekmez. $\mathbf{HOD}$'un $V_\beta$ dediği şey, daha küçük olan $V_\beta \cap \mathbf{HOD}$ kümesidir. Orada $\varphi$ başka bir eleman için, birkaç eleman için ya da hiçbir eleman için doğru olabilir. Bu yüzden “aşamalar mutlaktır” adımı çöker, çünkü bir $V_\beta$ aşaması kuvvet kümesine bağlıdır. $x$ kümesi $\mathbf{HOD}$'dadır, ama adı yalnızca $\mathbf{V}$ içinde işleyebilir.
2. $\mathbf{HOD}$, @thm:cstr-hod gereğince ZF'yi sağlar. ZF, $\mathbf{L} \subseteq \mathbf{HOD}$ olduğunu ispatlar. Bu teoremi $\mathbf{HOD}$ içinde okur ve $\mathbf{L}^{\mathbf{HOD}} \subseteq \mathbf{HOD}^{\mathbf{HOD}}$ elde ederiz. @thm:cstr-minimal gereğince $\mathbf{L}^{\mathbf{HOD}} = \mathbf{L}$. İkinci kapsama açıktır, çünkü $\mathbf{HOD}^{\mathbf{HOD}}$, $\mathbf{HOD}$'un elemanlarından oluşur.
3. Evet. $\mathbf{L}$ içinde $\mathbf{V} = \mathbf{L}$ cümlesi doğrudur ve @exr:cstr-v-l-hod gereğince bu, $\mathbf{V} = \mathbf{HOD}$ olmasını gerektirir.

[@mcaloon1974] gereğince $\mathbf{HOD}$, $\mathbf{HOD}^{\mathbf{HOD}}, \dots$ dizisinin ilk teriminde durması gerekmez. İspat zorlamayı kullanır ve onu burada vermiyoruz.
:::
