---
title: Çözümler
source: content/F2-logic/11-incompleteness/solutions.md
source_hash: "03406a9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inc-numbering
1. $\neg \neg \bot$ dizgisi $\langle 2, 2, 1 \rangle = 2^3 \cdot 3^3 \cdot 5^2$ verir. $< 0 \, 0$ dizgisi $\langle 16, 12, 12 \rangle = 2^{17} \cdot 3^{13} \cdot 5^{13}$ verir.
2. Hayır: $7$ onu böler ve $5$ bölmez. Evet: $2 \cdot 3 \cdot 5 = \langle 0, 0, 0 \rangle$.
3. Denetleyici, açık bir varsayım $T$ içinde değilse de “hayır” cevabını vermelidir. $T$'yi listeleyen bir program her aksiyomu sonlu bir süre sonra yazdırır ama bir cümlenin aksiyom olmadığını hiçbir zaman söylemez, bu yüzden denetleyici sonsuza kadar bekleyebilir.
:::

::: answer chk:inc-beta
1. Modüller $3, 5, 7, 9$'dur ve $100$'ün kalanları $1, 0, 2, 1$'dir.
2. İspat, $m_i$ ve $m_j$'nin ortak bir $p$ asalının $j - i$'yi böldüğünü, dolayısıyla $p \leq k$ olduğunu gösterir ve $p$'nin $d = s!$'i bölmesine ihtiyaç duyar. Bu, $k \leq s$ iken geçerlidir. $s < k$ ise $s$ ile $k$ arasındaki bir asal iki modülü bölebilir.
3. Formül şudur: $\exists c \, \exists d \; \bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \; \exists w < S(c) \; ( B(c, d, i, w) \wedge B(c, d, S(i), w \cdot S(i)) ) \wedge B(c, d, x, y) \bigr)$.
:::

::: answer chk:inc-representable
1. @prop:pa-numerals içindeki madde 1 gereğince $\mathsf{Q} \vdash \bar{n} \cdot \bar{n} = \overline{n^2}$. Eşitlik kurallarıyla $\mathsf{Q} \vdash \bar{n} \cdot \bar{n} = y \leftrightarrow y = \overline{n^2}$ olur ve ${\forall}\mathrm{I}$, $y$ üzerinden evrensel kapanışı verir.
2. $\mathrm{num}(2) = \langle 13, 13, 12 \rangle = 2^{14} \cdot 3^{14} \cdot 5^{13}$. $\neg = v_0 \, 0$ dizgisi $m = \langle 2, 9, 17, 12 \rangle = 2^3 \cdot 3^{10} \cdot 5^{18} \cdot 7^{13}$ verir. $\mathrm{diag}(m)$ sayısı, bu $m$'nin sayı terimini içeren $\neg (\bar{m} = 0)$ cümlesine aittir.
3. Genel olarak hayır. Temsil edilebilirlik, $R$ içinde olmayan her $n$ için $\mathsf{Q} \vdash \neg \varphi(\bar{n})$ koşulunu da ister ve $\neg \varphi(\bar{n})$'nin $\mathfrak{N}$ içinde doğru olması $\mathsf{Q}$ içinde bir ispat vermez.
:::

::: answer chk:inc-diagonal
1. $\sigma$ sabit noktası için $\mathsf{Q} \vdash \sigma \leftrightarrow \overline{\ulcorner \sigma \urcorner} = \overline{\ulcorner \sigma \urcorner}$ olur, yani $\sigma$ kendi sayısının kendisine eşit olduğunu söyler. $\mathsf{Q}$ bunu ispatlar ve $\mathfrak{N}$ içinde doğrudur.
2. Ters yönde, $\mathrm{Diag}(\bar{m}, y) \wedge \psi(y)$ ifadesinde $y$ yerine $\overline{\ulcorner \sigma \urcorner}$ sayı terimini koyar.
3. “$\mathrm{Diag}(\bar{m}, y)$, öyleyse $y = \overline{\ulcorner \sigma \urcorner}$” adımında. Bu adım $\mathsf{Q}$ içindedir, bu yüzden $\mathsf{Q}$'nun her modelinde geçerli olmalıdır. $\mathrm{Diag}$ grafiği yalnızca $\mathfrak{N}$ içinde tanımlasaydı, bu argüman $\mathsf{Q}$'dan bir türetim değil, $\mathfrak{N} \models \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$ sonucunu verirdi.
:::

::: answer chk:inc-tarski
1. $\mathsf{Q} \vdash \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$ ifadesinden, bu iki yönlü koşullu önermenin $\mathfrak{N}$ içinde doğruluğuna geçilen adımda. Bu adım sağlamlık teoremine dayanır.
2. Doğru sınırlı cümleler $\mathrm{Tr}$'nin bir öz alt kümesini oluşturur. Teorem, $\mathrm{Tr}$ kümesinin tamamının tanımlanamaz olduğunu söyler ve bir alt kümesi tanımlanabilir olabilir.
3. Hayır. Cümlelerin Gödel numaralarının kümesi karar verilebilirdir, bu yüzden bir $\mathrm{Sent}(y)$ formülü onu tanımlar. $\theta(y)$ formülü $X$'i tanımlasaydı, $\mathrm{Sent}(y) \wedge \neg \theta(y)$ formülü $\mathrm{Tr}$'yi tanımlardı.
:::

::: answer chk:inc-statements
1. $\mathsf{PA}$'nın her aksiyomu $\mathfrak{N}$ içinde doğrudur, bu yüzden $\mathsf{PA}$ $\omega$-tutarlıdır ve madde 2 uygulanır.
2. $T$, $\mathfrak{N}$ içinde doğrudur, çünkü $G_{\mathsf{Q}}$, $\mathsf{Q}$ için madde 1 gereğince doğrudur. Bu yüzden $T$ $\omega$-tutarlıdır ve $\mathrm{Prf}_T$ ile kurulan ve $G_{\mathsf{Q}}$'dan farklı olan kendi $G_T$ cümlesine karar vermez.
3. Tutarsız bir teori $\bot$'u ispatlar ve $\bot$'dan ${\bot}\mathrm{E}$ ile her cümle çıkar. $T$'nin tutarlı olduğu hipotezi, iki teoremde de bu durumu dışarıda bırakır.
:::

::: answer chk:inc-road
1. Dilinde çarpma yoktur, bu yüzden $\mathsf{Q}$'yu içermez.
2. $\mathfrak{M} \models \neg G_{\mathsf{PA}}$, dolayısıyla $\mathfrak{M} \models \mathrm{Prov}_{\mathsf{PA}}(\overline{\ulcorner G_{\mathsf{PA}} \urcorner})$ ve böyle bir $c$ vardır. @thm:inc-first içindeki madde 1 gereğince $\mathsf{PA} \nvdash G_{\mathsf{PA}}$, yani her $n$ için $\mathsf{Q} \vdash \neg \mathrm{Prf}_{\mathsf{PA}}(\bar{n}, \overline{\ulcorner G_{\mathsf{PA}} \urcorner})$. Bu cümleler $\mathfrak{M}$ içinde doğrudur, bu yüzden her $n$ için $c \neq \bar{n}^{\mathfrak{M}}$.
3. @cor:inc-church ispatı, $T \vdash \sigma$ sorusuna karar veren bir programdan başlar ve teoremler kümesini doğrudan temsil eder. @thm:inc-first ispatı ise $T$'den türetimleri temsil eden $\mathrm{Prf}_T$ formülüne ihtiyaç duyar ve türetim denetleyicisi karar verilebilir bir aksiyom kümesi ister.
:::

## Alıştırmalar

::: solution exr:inc-code
1. $\forall v_0 = v_0 \, v_0$ ifadesi $\langle 7, 17, 9, 17, 17 \rangle = 2^8 \cdot 3^{18} \cdot 5^{10} \cdot 7^{18} \cdot 11^{18}$ verir. $< 0 \, S \, 0$ ifadesi $\langle 16, 12, 13, 12 \rangle = 2^{17} \cdot 3^{13} \cdot 5^{14} \cdot 7^{13}$ verir. $(\bot \to \bot)$ ifadesi $\langle 10, 1, 5, 1, 11 \rangle = 2^{11} \cdot 3^2 \cdot 5^6 \cdot 7^2 \cdot 11^{12}$ verir.
2. Üsler $\langle 2, 9, 12, 12 \rangle$ verir. Bu, $\neg = 0 \, 0$ dizgisidir, yani $\neg (0 = 0)$.
:::

::: solution exr:inc-decode
1. $72 = \langle 2, 1 \rangle$, yani $\neg \bot$ formülü.
2. $100$ bir kod değildir: $5$ onu böler ve $3$ bölmez.
3. $108 = \langle 1, 2 \rangle$, $\bot \neg$ dizgisidir ve bu bir formül değildir.
4. $6 = \langle 0, 0 \rangle$ bir koddur ama hiçbir sembolün numarası $0$ değildir, bu yüzden bir dizginin numarası değildir.
5. Sayı $\langle 9, 17, 12 \rangle$ olur. Bu, $= v_0 \, 0$ dizgisidir, yani $x = 0$ formülü.
:::

::: solution exr:inc-beta-values
1. Modüller $4, 7, 10, 13$'tür ve $1000$'in kalanları $0, 6, 0, 12$'dir.
2. $763\,101 = 7 \cdot 109\,014 + 3 = 13 \cdot 58\,700 + 1 = 19 \cdot 40\,163 + 4 = 25 \cdot 30\,524 + 1 = 31 \cdot 24\,616 + 5$.
3. $d = 0$ ise her modül $1$'dir ve $1$ modülündeki her kalan $0$'dır.
:::

::: solution exr:inc-injective
1. İki kod da $2^1 = 2^1 \cdot 3^0$'dır.
2. Her girdi en az $1$ ise $p_1, \dots, p_k$ asallarının her biri kodu böler. Bu durumda $k$, kodu bölen en büyük asalın indisidir ve girdiler üslerdir. Her sembol numarası en az $1$'dir.
3. Son girdi $0$ değilse $p_k$ kodu böler ve onu bölen en büyük asaldır. Böylece $k$ belirlenir ve girdiler üslerdir. Bir türetim kodunun son girdisi bir formülün ya da bir öncülün numarasıdır, bu yüzden en az $2$'dir. Ağaç üzerinde tümevarımla, kodlar türetimleri yine belirler.
:::

::: solution exr:inc-find-beta
1. $s = 2$, $d = 2! = 2$ ve modüller $3, 5, 7$'dir. Adım $i = 0$: $t = 2$, dolayısıyla $c = 2$ ve $M = 3$. Adım $i = 1$: $2 + 3t \equiv 0 \pmod 5$ ifadesi $t = 1$ verir, dolayısıyla $c = 5$ ve $M = 15$. Adım $i = 2$: $5 + 15 t \equiv 1 \pmod 7$ ve $15 \equiv 1$, dolayısıyla $t = 3$, $c = 50$ ve $M = 105$.
2. Evet. Çin kalan teoremine göre bu üç kalana sahip sayılar $105$ modülünde tek bir sınıf oluşturur ve $50$ bunların en küçüğüdür.
:::

::: solution exr:inc-double
1. @prop:pa-numerals içindeki madde 1 gereğince $\mathsf{Q} \vdash \bar{n} + \bar{n} = \overline{2n}$. Eşitlik kurallarıyla, bir $y$ değişkeni için $\mathsf{Q} \vdash y = \bar{n} + \bar{n} \leftrightarrow y = \overline{2n}$ olur ve ${\forall}\mathrm{I}$ iddiayı verir.
2. Bu, @prop:pa-numerals içindeki madde 4'tür.
3. $a_i = F_i$ olacak şekilde $a_0, \dots, a_{x + 1}$ dizisini kullanın:
$$ \begin{aligned} \exists c \, \exists d \; \Bigl( &B(c, d, 0, 0) \wedge B(c, d, \bar{1}, \bar{1}) \\ &\wedge \forall i < x \; \exists u < S(c) \; \exists w < S(c) \; \bigl( B(c, d, i, u) \wedge B(c, d, S(i), w) \wedge B(c, d, S(S(i)), u + w) \bigr) \\ &\wedge B(c, d, x, y) \Bigr) . \end{aligned} $$
:::

::: solution exr:inc-formula-codes
1. @alg:inc-decode algoritmasını çalıştırın. Adım 1, sayının bir kod olup olmadığını sınamak için @prop:inc-coding-injective içindeki madde 2'yi kullanır. Her adım durur, bu yüzden algoritma karar verir.
2. Sayının kodunu çözün, sonra formülün serbest değişkenlerini kuruluşu üzerinde özyinelemeyle hesaplayın ve hiç yoksa evet cevabını verin.
3. Aksiyomların sekiz Gödel numarasını bir kez hesaplayın ve karşılaştırın. @prop:inc-coding-injective içindeki madde 3 gereğince bir sayı ancak ve ancak bu sekiz sayıdan biriyse bir aksiyoma aittir.
:::

::: solution exr:inc-con-pa
1. $T \vdash \bot$ ise ${\neg}\mathrm{I}$ ile $\mathsf{PA} \vdash \neg \neg \mathrm{Con}_{\mathsf{PA}}$ olur, dolayısıyla $\mathsf{PA} \vdash \mathrm{Con}_{\mathsf{PA}}$. $\mathsf{PA}$ tutarlı olduğu için bu, @thm:inc-second ile çelişir.
2. $\varphi(x) = \mathrm{Prf}_{\mathsf{PA}}(x, \bar{4})$ olsun. $\neg \mathrm{Con}_{\mathsf{PA}}$, $\neg \neg \exists x \, \varphi(x)$ olduğundan $T \vdash \exists x \, \varphi(x)$. Hiçbir $n$, $\mathsf{PA}$'dan $\bot$'un bir türetiminin kodu değildir, bu yüzden her $n$ için $\mathsf{Q} \vdash \neg \varphi(\bar{n})$.
3. Hayır: $\mathsf{PA}$ tutarlıdır, bu yüzden $\neg \mathrm{Con}_{\mathsf{PA}}$, $\mathfrak{N}$ içinde yanlıştır. Böylece $T$ tutarlıdır, $\mathsf{Q}$'yu içerir, karar verilebilir bir aksiyom kümesine sahiptir ve $\omega$-tutarlı değildir. Tutarlılık $\omega$-tutarlılık vermez ve @thm:inc-first içindeki madde 2, $T$'ye uygulanmaz.
:::

::: solution exr:inc-compute
1. Resmî dizgi $\forall v_0 \, \neg = S v_0 \, 0$'dır ve numarası $\langle 7, 17, 2, 9, 13, 17, 12 \rangle = 2^8 \cdot 3^{18} \cdot 5^3 \cdot 7^{10} \cdot 11^{14} \cdot 13^{18} \cdot 17^{13}$'tür. Bu sayı $73$ basamaklıdır ve $148\,124\,492\,391$ ile başlar. Kod çözme aksiyomu verir.
2. $\mathrm{num}(0) = 2^{13} = 8192$ ve $\mathrm{num}(1) = 2^{14} \cdot 3^{13}$. $n = 0, \dots, 5$ için basamak sayıları $4, 11, 20, 32, 47, 62$'dir.
3. Algoritma $d = 120$ ve $c = 1\,041\,664\,367\,186$ verir. İki çift de diziyi kodlar. İspat $d = s!$ alır ve bu, burada gerekenden çok daha büyüktür.
:::

::: solution exr:inc-beta-lcm
1. $d$, $1, \dots, s$ sayılarının en küçük ortak katı olsun. Bir $p$ asalı $i < j$ için $m_i$ ve $m_j$'yi bölüyorsa, daha önceki gibi $p$, $j - i$'yi böler, dolayısıyla $p \leq s$ olur ve $p$, $d$'yi böler. O zaman $p$, $m_i - (i + 1) d = 1$'i böler ve bu yanlıştır. Ayrıca $a_i \leq s \leq d < m_i$. İspatın geri kalanı değişmez.
2. Modüller $4, 7, 10, 13$'tür. $\beta(c, 3, 0) = 1$ için $c$ tek sayı olmalıdır ve $\beta(c, 3, 2) = 0$ için $10$, $c$'yi bölmelidir. Hiçbir $c$ iki özelliğe birden sahip değildir.
:::

::: solution exr:inc-diagonal-parameters
Değişkenleri, $x$ ve $y$, $z_1, \dots, z_j$'den farklı olacak ve $x$, $\psi$ içinde bulunmayacak biçimde yeniden adlandırın. Serbest değişkenleri $x, z_1, \dots, z_j$ arasında olan bir formülün $m$ numarası için, $\mathrm{diag}(m)$ o formülde $x$'in serbest bulunuşları yerine $\bar{m}$ konarak elde edilen formülün numarası olsun ve aksi hâlde $\mathrm{diag}(m) = 0$ olsun. Bir program bunu hesaplar, dolayısıyla bir $\mathrm{Diag}$ formülü onu temsil eder. $\chi_0(x, z_1, \dots, z_j) = \exists y \, (\mathrm{Diag}(x, y) \wedge \psi(y, z_1, \dots, z_j))$, $m = \ulcorner \chi_0 \urcorner$ ve $\chi = \chi_0(\bar{m}, z_1, \dots, z_j)$ olsun. O zaman $\mathrm{diag}(m) = \ulcorner \chi \urcorner$ ve $\mathsf{Q} \vdash \forall y \, (\mathrm{Diag}(\bar{m}, y) \leftrightarrow y = \overline{\ulcorner \chi \urcorner})$. @thm:inc-diagonal ispatındaki iki türetim, $z_1, \dots, z_j$ serbest değişkenleriyle de geçer, çünkü içlerindeki hiçbir kural bu değişkenleri bağlamaz.
:::

::: solution exr:inc-tarski-models
1. $\lambda$, $\neg \mathrm{True}(y)$ için bir sabit nokta olsun. $\mathfrak{M} \models \mathsf{Q}$ olduğundan sağlamlık $\mathfrak{M} \models \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$ verir. $\mathrm{True}$'nun özelliğiyle, $\mathfrak{M} \models \lambda$ ancak ve ancak $\mathfrak{M} \not\models \lambda$ ise doğrudur.
2. Böyle bir formül, $\mathsf{Q}$'nun bir modeli olan $\mathfrak{N}$ içinde madde 1'deki özelliğe sahip olurdu.
:::

::: solution exr:inc-th-not-listable
1. Bir programın $\operatorname{Th}(\mathfrak{N})$'yi listelediğini varsayın. Bir $n$ sayısı için kodunu çözün. Sayı bir cümle değilse hayır deyin. Bir $\sigma$ cümlesiyse, $\sigma$ ya da $\neg \sigma$ görünene kadar listeyi çalıştırın (biri doğru olduğundan bu olur) ve $\sigma$ görünürse evet deyin. Bu, $\mathrm{Tr}$'ye karar verir. @prop:inc-representability içindeki madde 2 gereğince bir $\theta$ formülü $\mathrm{Tr}$'yi $\mathsf{Q}$ içinde temsil eder ve $\mathfrak{N} \models \mathsf{Q}$ olduğundan $\theta$, $\mathrm{Tr}$'yi $\mathfrak{N}$ içinde tanımlar. Bu, @thm:inc-tarski ile çelişir.
2. Tüm $(n, k)$ çiftlerini sabit bir sırayla gezin. Her çift için $n$'nin kodunu çözün ve bunun $\varphi$ sınırlı olmak üzere $\exists x \, \varphi(x)$ biçiminde bir cümle olup olmadığını sınayın. Öyleyse $\mathfrak{N} \models \varphi(\bar{k})$ sorusuna @alg:pa-delta-zero ile karar verin ve cevap evet ise $n$'yi yazdırın. Doğru bir $\Sigma_1$ cümlesinin bir $k$ tanığı vardır, bu yüzden numarası yazdırılır ve başka hiçbir sayı yazdırılmaz.
:::

::: solution exr:inc-rosser
1. İlk iddia, $n$ üzerinde tümevarım. $v + z = 0$ olsun. $z \neq 0$ ise Q3'e göre $z = S(w)$ olur ve Q5 ile Q1'e göre $v + S(w) = S(v + w) \neq 0$ çıkar, bu bir çelişkidir. $n + 1$ için $v + z = S(\bar{n})$ olsun. $z \neq 0$ ise $z = S(w)$, $S(v + w) = S(\bar{n})$ ve Q2'ye göre $v + w = \bar{n}$ olur. $n$ için iddiaya göre $w$, $\bar{0}, \dots, \bar{n}$ sayılarından biridir, dolayısıyla $z$, $\bar{1}, \dots, \overline{n + 1}$ sayılarından biridir. İkinci iddia: $n = 0$ için Q4'e göre $x + 0 = x$, yani $\bar{0} \leq x$. $n + 1$ için $x \neq 0$ ise $x = S(y)$. $n$ için iddiaya göre $y$, $\bar{0}, \dots, \bar{n}$ sayılarından biridir ya da bir $v$ için $v + \bar{n} = y$ olur. O zaman Q5'e göre $x = S(v + \bar{n}) = v + S(\bar{n})$.
2. $\mathrm{Neg}$ değillemeyi temsil ettiğinden $\mathsf{Q} \vdash R_T \leftrightarrow \forall x \, (\mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner}) \to \exists z \, (z \leq x \wedge \mathrm{Prf}_T(z, \overline{\ulcorner \neg R_T \urcorner})))$. Kodu $n$ olan bir türetimle $T \vdash R_T$ olduğunu varsayın. $T$ tutarlı olduğundan $T \nvdash \neg R_T$, dolayısıyla her $k$ için $\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{k}, \overline{\ulcorner \neg R_T \urcorner})$. $x = \bar{n}$ koyun: $z \leq \bar{n}$ tanığı, madde 1 gereğince $\bar{0}, \dots, \bar{n}$ sayılarından biridir ve her biri çürütülür. Böylece $T \vdash \neg R_T$ olur ve $T$ tutarsızdır. Kodu $n$ olan bir türetimle $T \vdash \neg R_T$ olduğunu varsayın. O zaman $T \nvdash R_T$, dolayısıyla $\mathsf{Q}$, her $k$ için $\mathrm{Prf}_T(\bar{k}, \overline{\ulcorner R_T \urcorner})$'yi çürütür ve $\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \neg R_T \urcorner})$. $\mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner})$ olacak şekilde bir $x$ alın. Madde 1 gereğince $x$, çürütülen $\bar{0}, \dots, \bar{n}$ sayılarından biridir ya da $\bar{n} \leq x$ olur ve o zaman $z = \bar{n}$ bir tanıktır. Böylece $\mathsf{Q} \vdash R_T$ olur ve $T$ tutarsızdır.
:::

::: solution exr:inc-godel-paper
Makale $\mathcal{L}_A$ içinde değil, doğal sayılar üzerine kurulmuş bir tipler sisteminde çalışır. Temel işaretlere $1$'den $13$'e kadar tek sayıları, değişkenlere ise $13$'ün üstündeki asalların kuvvetlerini verir. Bir $n_1, \dots, n_k$ dizisi, $n_i$ üssüyle $2^{n_1} \cdot 3^{n_2} \cdots p_k^{n_k}$ numarasını alır: her işaretin numarası en az $1$'dir, bu yüzden hiçbir şey kaybolmaz. Bir ispat formüllerin bir dizisidir ve kodların bir dizisi olarak kodlanır. Sonra her biri önceki tanımlardan özyineleme ve sınırlı niceleyicilerle elde edilen bir tanımlar zinciri bölünebilirliğe, asallara ve diziler üzerindeki işlemlere ulaşır. Zincir değişkenler, formüller, yerine koyma, aksiyomlar, doğrudan sonuç ve “$x$, $y$'nin bir ispatıdır” bağıntısıyla sürer. Son tanım olan “$y$ ispatlanabilirdir”, $x$ üzerinde sınırsız bir niceleyici ekler.
:::

::: solution exr:inc-smith
D1, @sec:inc-statements içindeki ilk maddedir. Yalnızca $\mathrm{Prf}_T$'nin $T$'den türetimleri $\mathsf{Q}$ içinde temsil ettiğini kullanır, bu yüzden $\mathsf{Q}$'yu içeren her $T$ için geçerlidir. D3, D1'in $T$'nin içinde yapılmış hâlidir: $T$'nin, doğru her $\Sigma_1$ cümlesinin ispatlanabilir olduğunu ispatlamasını ister. Bu olgunun ispatı formülün kuruluşu üzerinde bir tümevarımdır ve $T$'nin içinde tümevarım şemasının kullanılmasına dönüşür. $\mathsf{Q}$'nun tümevarım aksiyomları yoktur ve @prop:inc-derivability-conditions önermesinin $T$'nin $\mathsf{PA}$'yı içermesini istemesinin nedeni budur.
:::
