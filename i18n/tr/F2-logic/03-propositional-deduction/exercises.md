---
title: Alıştırmalar
source: content/F2-logic/03-propositional-deduction/exercises.md
source_hash: "45540da9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pnd-derive-basic {level=1}
Her iddia için bir türetim verin.

1. $\vdash (p \wedge q) \to (p \vee q)$
2. $p \to (q \to r) \vdash q \to (p \to r)$
3. $\vdash (p \to q) \to ((q \to r) \to (p \to r))$
4. $p \vee p \vdash p$
:::

::: exercise exr:pnd-find-fault {level=1}
Bu ağaçların hiçbiri, son formülün hiçbir varsayım olmadan bir türetimi değildir. Her birindeki hatayı bulun ve ağacın bir varsayım kümesinden türetim olup olmadığını söyleyin.

1. $\dfrac{\dfrac{[p]^1}{p \vee q}\ {\vee}\mathrm{I}}{q \to (p \vee q)}\ {\to}\mathrm{I}^1$
2. $\dfrac{p \to q \quad q}{p}\ {\to}\mathrm{E}$
3. $\dfrac{p \vee q \quad [p]^1 \quad \dfrac{[q]^2}{p \vee q}\ {\vee}\mathrm{I}}{p}\ {\vee}\mathrm{E}^{1, 2}$
4. $\dfrac{\dfrac{[p]^1}{p \to p}\ {\to}\mathrm{I}^1 \qquad [p]^1}{(p \to p) \wedge p}\ {\wedge}\mathrm{I}$
:::

::: exercise exr:pnd-open-assumptions {level=1}
Her türetimin açık varsayımlarını ve en küçük $\Gamma$ ile gösterdiği $\Gamma \vdash \varphi$ iddiasını bulun.

1. $\dfrac{\dfrac{p \wedge q}{p}\ {\wedge}\mathrm{E} \qquad \dfrac{r}{r \vee s}\ {\vee}\mathrm{I}}{p \wedge (r \vee s)}\ {\wedge}\mathrm{I}$, $r$ yaprağında 1 etiketiyle.
2. $\dfrac{p \vee q \quad \dfrac{p}{q \vee p}\ {\vee}\mathrm{I} \quad \dfrac{q}{q \vee p}\ {\vee}\mathrm{I}}{q \vee p}\ {\vee}\mathrm{E}^{1, 2}$, $p \vee q$ ve $p$ yapraklarında 1 etiketiyle, $q$ yaprağında 2 etiketiyle.
3. @ex:pnd-curry örneğindeki ağacın son adımı olmadan hâli.
:::

::: exercise exr:pnd-negation {level=1}
Sezgici türetimler verin.

1. $\varphi \to \psi \vdash_{\mathrm{i}} \neg \neg \varphi \to \neg \neg \psi$
2. $\vdash_{\mathrm{i}} \neg (\varphi \leftrightarrow \neg \varphi)$
3. $\varphi \vee \psi \vdash_{\mathrm{i}} \neg (\neg \varphi \wedge \neg \psi)$
:::

::: exercise exr:pnd-distributive {level=2}
Dört iddianın sezgici türetimlerini verin.

1. $\varphi \wedge (\psi \vee \chi) \vdash_{\mathrm{i}} (\varphi \wedge \psi) \vee (\varphi \wedge \chi)$ ve karşıtı.
2. $\varphi \vee (\psi \wedge \chi) \vdash_{\mathrm{i}} (\varphi \vee \psi) \wedge (\varphi \vee \chi)$ ve karşıtı.
:::

::: exercise exr:pnd-linear {level=2}
1. $\vdash (\varphi \to \psi) \vee (\psi \to \varphi)$ iddiasını ispatlayın. $\varphi$ için @prop:pnd-excluded-middle ve @prop:pnd-cut kullanın.
2. $\neg ((\varphi \to \psi) \vee (\psi \to \varphi))$ varsayımıyla başlayıp RAA ile biten ikinci bir türetim verin.
3. Formülü iki önerme hakkında bir ifade olarak okuyun. İlk bakışta neden şaşırtıcıdır?
:::

::: exercise exr:pnd-iff {level=2}
$\varphi \leftrightarrow \psi$ ifadesinin $(\varphi \to \psi) \wedge (\psi \to \varphi)$ yerine geçtiğini hatırlayın. Şunları türetin:

1. $\vdash (\varphi \leftrightarrow \psi) \to (\psi \leftrightarrow \varphi)$;
2. $\varphi \leftrightarrow \psi, \psi \leftrightarrow \chi \vdash \varphi \leftrightarrow \chi$;
3. $\varphi \leftrightarrow \psi \vdash \neg \varphi \leftrightarrow \neg \psi$, RAA kullanmadan.
:::

::: exercise exr:pnd-fitch-to-tree {level=2}
İşte kutulu satırlar olarak bir türetim. 1. satırın kutusu 8. satıra, 2. satırın kutusu 7. satıra kadar uzanır.

| Satır | Formül | Gerekçe |
| --- | --- | --- |
| 1 | $(p \to q) \wedge (p \to r)$ | varsay |
| 2 | $p$ | varsay |
| 3 | $p \to q$ | ${\wedge}\mathrm{E}\ 1$ |
| 4 | $q$ | ${\to}\mathrm{E}\ 3, 2$ |
| 5 | $p \to r$ | ${\wedge}\mathrm{E}\ 1$ |
| 6 | $r$ | ${\to}\mathrm{E}\ 5, 2$ |
| 7 | $q \wedge r$ | ${\wedge}\mathrm{I}\ 4, 6$ |
| 8 | $p \to (q \wedge r)$ | ${\to}\mathrm{I}\ [2, 7]$ |
| 9 | $((p \to q) \wedge (p \to r)) \to (p \to (q \wedge r))$ | ${\to}\mathrm{I}\ [1, 8]$ |

1. Satırları bir ağaca dönüştürün. Ağacın kaç düğümü var ve neden satır listesinden büyüktür?
2. @ex:pnd-curry örneğindeki türetimi kutulu satırlar olarak yazın. Kaç satırı var ve ağacın kaç düğümü var?
:::

::: exercise exr:pnd-labels {level=2}
1. @sec:pnd-derived-rules kısmındaki etiketler üzerine gözlemi türetimler üzerinde tümevarımla ispatlayın. $(\varphi, n)$, $D$'nin bir açık varsayımı olsun. Bu çifti taşıyan ve açık olan her yaprak $0$ etiketini alırsa, sonuç aynı sonuçlu bir türetimdir.
2. Her türetimin, aynı sonuç ve aynı açık varsayımlarla, iki kapatma kuralının aynı etiketi taşımayacağı ve her ${\vee}\mathrm{E}$'nin iki etiketinin farklı olacağı biçimde yeniden etiketlenebileceğini ispatlayın.
3. 2\. maddedeki yeniden etiketlemeden sonra, $n \geq 1$ etiketli bir varsayımın ancak ve ancak $n$ etiketli kural onun altında, kuralın adlandırdığı öncülde yer alıyorsa kapatıldığını gösterin.
:::

::: exercise exr:pnd-compute {level=2 compute=true}
examples/F2/nd paketini kullanın ya da @alg:pnd-check algoritmasını izleyen kendi denetleyicinizi yazın.

1. @ex:pnd-or-commute örneğindeki, @prop:pnd-peirce önermesindeki ve @ex:pnd-curry örneğindeki türetimleri, harfler için $p$, $q$ ve $r$ ile metin biçiminde yazın ve denetleyin.
2. @exr:pnd-find-fault alıştırmasındaki ağaçları metin biçiminde yazın ve denetleyicinin iletilerini cevaplarınızla karşılaştırın.
3. @ex:pnd-hilbert-identity örneğindeki beş satırı `ToND` ile bir ağaca dönüştürün. Ağacın kaç düğümü var ve neden?
:::

::: exercise exr:pnd-deduce-bound {level=3}
1. Durum 1'deki beş satır yalnızca bir kez yazılırsa, @thm:pnd-deduction ispatının $m$ satırlık bir Hilbert türetimini en çok $3m + 2$ satırlık bir türetime dönüştürdüğünü ispatlayın. Sınıra ne zaman ulaşılır?
2. İspatı, $\{p, p \to q, q \to r\}$ kümesinden $p$, $p \to q$, $q$, $q \to r$, $r$ türetimine $\varphi = p$ ile elle uygulayın. Sonuç kaç satırdır?
3. @thm:pnd-deduction teoremini, $\{\varphi_1, \dots, \varphi_k\}$ kümesinden $m$ satırlık bir türetime $k$ kez uygulayın. Sonucun satır sayısı için bir üst sınır verin.
:::

::: exercise exr:pnd-hilbert-all {level=3}
@def:pnd-hilbert-system tanımındaki Hilbert sistemini, $\varphi \wedge \psi \to \varphi$, $\varphi \wedge \psi \to \psi$, $\varphi \to (\psi \to \varphi \wedge \psi)$, $\varphi \to \varphi \vee \psi$, $\psi \to \varphi \vee \psi$ ve $(\varphi \to \chi) \to ((\psi \to \chi) \to (\varphi \vee \psi \to \chi))$ aksiyom şemalarıyla $\wedge$, $\vee$, $\to$ ve $\bot$ içindeki bütün formüllere genişletin.

1. @thm:pnd-deduction teoreminin genişletilmiş sistem için de geçerli olduğunu gösterin.
2. Bütün formüller için, genişletilmiş sistemde ancak ve ancak $\Gamma \vdash \varphi$ ise $\Gamma \vdash_{\mathrm{H}} \varphi$ olduğunu gösterin.
:::

::: exercise exr:pnd-cut-size {level=3}
1. $D$'nin $d$ düğümü olsun, $E$'nin $e$ düğümü olsun ve bunların $k$ tanesi açık $\varphi$ yaprağı olsun. @prop:pnd-cut önermesindeki türetimin kaç düğümü vardır?
2. $\alpha_i = p_{i-1} \to (p_{i-1} \to p_i)$ olsun. $\alpha_i$ ve $p_{i-1}$ varsayımlarından $p_i$'nin, iki tane $p_{i-1}$ yaprağı olan bir $E_i$ türetimini verin. $E_1$'i kesme ile $E_2$'nin içine, sonucu $E_3$'ün içine yerleştirin ve böyle devam edin. Elde ettiğiniz, $\alpha_1, \dots, \alpha_n, p_0$ varsayımlarından $p_n$'nin türetiminin kaç düğümü vardır?
3. Aynı varsayımlardan, düğüm sayısı $n$'ye göre doğrusal olan bir $p_n$ türetimi bulun.
:::

::: exercise exr:pnd-peirce-em {level=3}
$\mathrm{EM}$, bütün $\alpha \vee \neg \alpha$ formüllerinin kümesi olsun.

1. $\varphi \vee \neg \varphi \vdash_{\mathrm{i}} ((\varphi \to \psi) \to \varphi) \to \varphi$ olduğunu gösterin.
2. $\varphi \vee \neg \varphi \vdash_{\mathrm{i}} \neg \neg \varphi \to \varphi$ olduğunu gösterin.
3. Ancak ve ancak $\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$ ise $\Gamma \vdash \varphi$ olduğunu ispatlayın. RAA'nın her adımını bir ${\vee}\mathrm{E}$ adımıyla değiştirin.
:::

::: exercise exr:pnd-glivenko-one {level=3}
Üç klasik yasanın çift değillemelerinin sezgici türetimlerini verin:

1. $\vdash_{\mathrm{i}} \neg \neg (\neg \neg \varphi \to \varphi)$;
2. $\vdash_{\mathrm{i}} \neg \neg (((\varphi \to \psi) \to \varphi) \to \varphi)$;
3. $\vdash_{\mathrm{i}} \neg \neg ((\varphi \to \psi) \vee (\psi \to \varphi))$.
:::

::: exercise exr:pnd-gentzen {level=4 source=gentzen1935}
G. Gentzen'in NJ hesabında bu bölümün RAA dışındaki kuralları vardır ama bu hesap $\neg$ sembolünü kendi başına bir bağlaç olarak ele alır. $\neg$ için kuralları ${\neg}\mathrm{I}$ ($[\varphi]$'den $\bot$ türetiminden $\neg \varphi$ çıkar) ve ${\neg}\mathrm{E}$ ($\varphi$ ve $\neg \varphi$'den $\bot$ çıkar) kurallarıdır. Klasik hesabı NK, $\varphi \vee \neg \varphi$ formüllerini kapatma gerektirmeyen varsayımlar olarak ekler.

1. $\neg$ bir bağlaç olarak alındığında NJ'nin $\neg \varphi \to (\varphi \to \bot)$ ve $(\varphi \to \bot) \to \neg \varphi$ formüllerini türettiğini gösterin. Yani NJ, bu bölümün RAA'sız sistemiyle uyuşur.
2. NK ile bizim doğal çıkarımımızın aynı formülleri türettiğini göstermek için @exr:pnd-peirce-em alıştırmasını kullanın.
3. Sekans hesabında, bir sekansın her iki yanındaki formüllerin sırası önemli değildir. Bir $\Gamma \Rightarrow \Delta$ sekansı, şu üçünü içeren kurallarla $\varphi \Rightarrow \varphi$ aksiyomlarından türetilebilir. $\varphi, \Gamma \Rightarrow \Delta$'dan $\Gamma \Rightarrow \Delta, \neg \varphi$ çıkar. $\Gamma \Rightarrow \Delta, \varphi$'den $\Gamma \Rightarrow \Delta, \varphi \vee \psi$ çıkar, aynısı $\psi \vee \varphi$ ile de geçerlidir. $\Gamma \Rightarrow \Delta, \chi, \chi$'den $\Gamma \Rightarrow \Delta, \chi$ çıkar. $\Rightarrow p \vee \neg p$ sekansını türetin. Türetim neden sağ yanda iki formül gerektirir?
:::

::: exercise exr:pnd-frege {level=4 source=frege1879}
@exr:plf-frege, Frege'nin *Begriffsschrift* kitabındaki altı önermesel aksiyomu $a$, $b$, $c$, $d$ harfleriyle listeler. $\neg$ sembolünü $\cdot \to \bot$ olarak okuyun.

1. Frege'nin ilk iki aksiyomu, harflerin adları farkıyla H1 ve H2'dir. Üçüncü aksiyomunun, $(d \to (b \to a)) \to (b \to (d \to a))$, Hilbert sisteminde H3 olmadan H1 ve H2'den türetilebildiğini gösterin. @thm:pnd-deduction teoremini kullanın.
2. Dördüncü ve altıncı aksiyomlarının, $(b \to a) \to (\neg a \to \neg b)$ ve $a \to \neg \neg a$, H1 ve H2'den türetilebildiğini gösterin.
3. Beşinci aksiyomu H3'tür. Frege'nin aksiyomlarının modus ponens ile türettiği her formülün, @def:pnd-hilbert-system tanımındaki Hilbert sisteminde türetilebilir olduğu sonucuna varın.
:::

::: exercise exr:pnd-glivenko {level=4 source=vandalen2013}
Glivenko teoremini ispatlayın: $\vdash \varphi$ ise $\vdash_{\mathrm{i}} \neg \neg \varphi$.

1. $\neg \neg (\alpha \to \beta), \neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg \beta$, $\neg \neg \alpha, \neg \neg \beta \vdash_{\mathrm{i}} \neg \neg (\alpha \wedge \beta)$ ve $\neg \neg \bot \vdash_{\mathrm{i}} \bot$ olduğunu gösterin.
2. Türetimler üzerinde tümevarımla gösterin: $D$, $\Gamma$'dan $\psi$'yi türetiyorsa $\{\neg \neg \gamma : \gamma \in \Gamma\} \vdash_{\mathrm{i}} \neg \neg \psi$. ${\to}\mathrm{I}$ için önce $\neg \neg \alpha \to \neg \neg \beta \vdash_{\mathrm{i}} \neg \neg (\alpha \to \beta)$ olduğunu gösterin. RAA için @chk:pnd-classical sorusunun 1. maddesini kullanın.
3. Teoremi bunlardan çıkarın. Teorem $p \vee \neg p$ için ne verir ve bu, @sec:pnd-classical kısmıyla nasıl karşılaştırılır?
:::
