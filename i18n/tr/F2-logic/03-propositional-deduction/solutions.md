---
title: Çözümler
source: content/F2-logic/03-propositional-deduction/solutions.md
source_hash: "4d0d8c95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pnd-why
1. $2^{30}$ satır, $10^9$'dan fazla. Gerekçe: tümel evetleme doğruysa parçalarının her biri doğrudur ve $p_1$ bunlardan biridir.
2. Yalnızca $p \to q$. Diğer ikisi, üst dilde, formüller hakkında iddialardır.
3. 3\. özellik sağlanmaz: sistem hiçbir varsayım olmadan $\bot$'u ispatlar ve $\bot$, $\emptyset$'nin bir sonucu değildir. 1, 2 ve 4. özellikler sağlanabilir, örneğin “hiçbir öncül olmadan herhangi bir formülü çıkar” tek kuralına sahip bir sistem için.
:::

::: answer chk:pnd-trees
1. Evet, @def:pnd-derivation tanımındaki 1. adımla. Bu ağaç $p \vdash p$ ve $p$ içeren her $\Gamma$ için $\Gamma \vdash p$ gösterir.
2. $p$ ve $q$ içeren her $\Gamma$ için $\Gamma \vdash p \wedge q$ gösterir.
3. Hayır. ${\to}\mathrm{I}^1$ kuralı $p$'yi kapatır ve öncülünde $q \neq p$ olacak biçimde açık $(q, 1)$ ikilisi vardır, bu yüzden 2. adımın koşulu sağlanmaz.
:::

::: answer chk:pnd-and-implies
1. $[\varphi]^1$ ve $[\psi]^2$ varsayın. ${\wedge}\mathrm{I}$, $\varphi \wedge \psi$ verir ve $(\varphi \wedge \psi) \to \chi$ ile ${\to}\mathrm{E}$, $\chi$ verir. Sonra ${\to}\mathrm{I}^2$, $\psi \to \chi$ verir ve ${\to}\mathrm{I}^1$, $\varphi \to (\psi \to \chi)$ verir.
2. $[\varphi \wedge \psi]^1$ içinden ${\wedge}\mathrm{E}$, $\varphi$ verir ve ${\to}\mathrm{I}^1$ ilk formülü verir. İki yaprak $[\varphi]^1$ içinden ${\wedge}\mathrm{I}$, $\varphi \wedge \varphi$ verir ve ${\to}\mathrm{I}^1$ iki yaprağı da kapatır.
3. ${\wedge}\mathrm{E}$ (iki biçimi de), ana öncül $\varphi \wedge \psi$; ${\to}\mathrm{E}$, ana öncül $\varphi \to \psi$ (yan öncül $\varphi$); ${\vee}\mathrm{E}$, ana öncül $\varphi \vee \psi$; ve ${\bot}\mathrm{E}$, ana öncül $\bot$. RAA, $\bot$ satırındadır ama ikisinden de değildir.
:::

::: answer chk:pnd-or-negation
1. $[\neg (p \vee q)]^1$ varsayın. $p$ içinden ${\vee}\mathrm{I}$, $p \vee q$ verir ve ${\to}\mathrm{E}$, $\bot$ verir. Sonra ${\to}\mathrm{I}^1$, $\neg \neg (p \vee q)$ verir.
2. $\varphi \vee \psi$ üzerinde ${\vee}\mathrm{E}^{1, 2}$ kullanın. $[\varphi]^1$ durumunda $\neg \varphi$ ile ${\to}\mathrm{E}$, $\bot$ verir ve ${\bot}\mathrm{E}$, $\psi$ verir. $[\psi]^2$ durumu $\psi$ yaprağıdır. ${\bot}\mathrm{E}$ kuralı $\varphi$ durumunu halleder.
3. Evet. 2. adımın koşulu her öncülde ayrı ayrı denetlenir: 1 etiketi birinci durumda $\varphi$'yi, ikinci durumda $\psi$'yi kapatır.
:::

::: answer chk:pnd-classical
1. $[\neg \neg \neg \varphi]^1$ ve $[\varphi]^2$ varsayın. $[\neg \varphi]^3$ ve $\varphi$ ile $\bot$ elde edin, ${\to}\mathrm{I}^3$, $\neg \neg \varphi$ verir. $\neg \neg \neg \varphi$ ile ${\to}\mathrm{E}$, $\bot$ verir. Sonra ${\to}\mathrm{I}^2$, $\neg \varphi$ verir ve ${\to}\mathrm{I}^1$ formülü verir.
2. $[\neg \psi]^1$ ve $[\neg \varphi]^2$ varsayın. $\neg \varphi \to \psi$ ile ${\to}\mathrm{E}$, $\psi$ verir, $\neg \psi$ ile $\bot$ verir. $\mathrm{RAA}^2$, $\varphi$ verir ve ${\to}\mathrm{I}^1$, $\neg \psi \to \varphi$ verir. $\mathrm{RAA}^2$ adımı RAA ister; yerine ${\to}\mathrm{I}^2$ kullanılsaydı yalnızca $\neg \neg \varphi$ elde edilirdi.
3. Evet. @def:pnd-intuitionistic gereğince yalnızca RAA dışarıda bırakılmıştır ve ${\bot}\mathrm{E}$, sezgici mantığın dokuz kuralından biridir.
:::

::: answer chk:pnd-derived-rules
1. $$ \dfrac{\dfrac{\neg \psi \quad \dfrac{\varphi \to \psi \quad [\varphi]^1}{\psi}\ {\to}\mathrm{E}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1 $$
2. @prop:pnd-move-assumption önermesindeki soldan sağa yönü iki kez uygulayın: $\varphi, \psi \vdash \varphi \wedge \psi$ ifadesinden $\varphi \vdash \psi \to \varphi \wedge \psi$ gelir ve bundan $\vdash \varphi \to (\psi \to \varphi \wedge \psi)$ gelir.
3. Hayır. $\Gamma = \{p_1, p_2, \dots\}$ ve $\varphi = p_1 \wedge \dots \wedge p_{11}$ olsun. On ${\wedge}\mathrm{I}$ adımı $\Gamma \vdash \varphi$ verir. On formüllük bir $\Gamma_0$ alt kümesi, $i \leq 11$ olan bir $p_i$'yi içermez. $p_i$'yi yanlış, diğer değişkenleri doğru yapan atama $\Gamma_0$'ı sağlar, $\varphi$'yi sağlamaz; bu yüzden Bölüm 4'ün sağlamlık teoremiyle $\Gamma_0 \nvdash \varphi$.
:::

::: answer chk:pnd-hilbert
1. $\varphi = p \to q$ ve $\psi = r$ ile H1.
2. $\varphi \to \psi$, $\psi \to \chi$ ve $\varphi$ içinden $\varphi$, $\varphi \to \psi$, $\psi$, $\psi \to \chi$, $\chi$ satırları, 3. ve 5. satırlarda modus ponens ile bir Hilbert türetimidir. @thm:pnd-deduction $\varphi$'yi sağa taşır.
3. Hayır. @thm:pnd-hilbert-equivalent ispatında, H1, H2 ve modus ponens kullanan bir Hilbert türetimi, @ex:pnd-h1, @ex:pnd-h2 ve ${\to}\mathrm{E}$ kullanan, RAA içermeyen bir doğal çıkarım türetimine dönüşür. O hâlde $\vdash_{\mathrm{i}} \neg \neg p \to p$ çıkardı ve @sec:pnd-classical bunun yanlış olduğunu söyler.
:::

::: answer chk:pnd-checking
1. `(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))`, @sec:pnd-checking kısmındaki metin.
2. Bir hata: $q$ varsayımı, $p$'yi kapatan 1 etiketini taşıyor.
3. Hayır. 3. satır, 2. ve 3. satırların kutusundadır ve bu kutu, 4. satır yeni bir kutu açmadan önce biter. 5. satır kutunun dışındadır ve bir satır yalnızca kendi kutusunun ya da onu çevreleyen bir kutunun satırlarına başvurabilir.
:::

## Alıştırmalar

::: solution exr:pnd-derive-basic
1. $[p \wedge q]^1$ içinden ${\wedge}\mathrm{E}$, $p$ verir, ${\vee}\mathrm{I}$, $p \vee q$ verir ve ${\to}\mathrm{I}^1$ formülü verir.
2. $[q]^1$ ve $[p]^2$ varsayın. $p \to (q \to r)$ ve $p$ üzerinde ${\to}\mathrm{E}$, $q \to r$ verir, $q$ ile $r$ verir. Sonra ${\to}\mathrm{I}^2$, $p \to r$ verir ve ${\to}\mathrm{I}^1$, $q \to (p \to r)$ verir.
3. $[p \to q]^1$, $[q \to r]^2$ ve $[p]^3$ varsayın. İki ${\to}\mathrm{E}$ adımı önce $q$, sonra $r$ verir. Sonra ${\to}\mathrm{I}^3$, ${\to}\mathrm{I}^2$ ve ${\to}\mathrm{I}^1$ formülü verir.
4. Ana öncülü $p \vee p$ olan ve iki durumu $[p]^1$ ile $[p]^2$ olan, her biri $p$'nin tek düğümlü türetimi olan ${\vee}\mathrm{E}^{1, 2}$:
$$ \dfrac{p \vee p \quad [p]^1 \quad [p]^2}{p}\ {\vee}\mathrm{E}^{1, 2} $$
:::

::: solution exr:pnd-find-fault
1. ${\to}\mathrm{I}^1$, $q$'yu kapatır ama öncülünde açık $(p, 1)$ ikilisi vardır, bu yüzden 2. adımın koşulu sağlanmaz. Ağaç bir türetim değildir. $p$ yaprağına 0 etiketi verilirse, $p$'den $q \to (p \vee q)$'nun bir türetimi olur.
2. Bu, $p \to q$ ve $p$ içinden $q$ veren ${\to}\mathrm{E}$'nin bir örneği değildir. Adım, hükmü onaylama safsatasıdır ve ağaç bir türetim değildir. $p = 0$, $q = 1$ ataması $p \to q, q \nvDash p$ olduğunu gösterir.
3. ${\vee}\mathrm{E}$ içinde iki durum da kuralın sonucuyla bitmelidir. $[q]^2$ durumu $p$ ile değil $p \vee q$ ile biter, bu yüzden ağaç kuralın bir örneği değildir ve türetim değildir.
4. Sağdaki $p$ yaprağı ${\to}\mathrm{I}^1$ öncülünün dışındadır, bu yüzden hiçbir kural onu kapatmaz ve parantezler yanlıştır. Sağ yaprağı açık bir ağaç olarak, açık varsayımları $\{(p, 1)\}$ olan bir türetimdir. $\vdash (p \to p) \wedge p$ değil, $p \vdash (p \to p) \wedge p$ gösterir.
:::

::: solution exr:pnd-open-assumptions
1. Hiçbir kural kapatmaz, bu yüzden açık varsayımlar $(p \wedge q, 0)$ ve $(r, 1)$'dir ve ağaç $p \wedge q, r \vdash p \wedge (r \vee s)$ gösterir.
2. ${\vee}\mathrm{E}^{1, 2}$ 1 etiketini yalnızca birinci durumda, 2 etiketini yalnızca ikinci durumda kapatır. Ana öncül $p \vee q$ ikisinde de değildir, bu yüzden $(p \vee q, 1)$ açık kalır ve ağaç $p \vee q \vdash q \vee p$ gösterir.
3. ${\to}\mathrm{I}^1$ olmadan iki $\varphi \wedge \psi$ yaprağı açıktır: açık varsayımlar $(\varphi \to (\psi \to \chi), 0)$ ve $(\varphi \wedge \psi, 1)$'dir ve ağaç $\varphi \to (\psi \to \chi), \varphi \wedge \psi \vdash \chi$ gösterir.
:::

::: solution exr:pnd-negation
1. $[\neg \neg \varphi]^1$ ve $[\neg \psi]^2$ varsayın. $[\varphi]^3$ ve $\varphi \to \psi$ ile $\psi$ elde edin, $\neg \psi$ ile $\bot$ elde edin; ${\to}\mathrm{I}^3$, $\neg \varphi$ verir. $\neg \neg \varphi$ ile ${\to}\mathrm{E}$, $\bot$ verir. Sonra ${\to}\mathrm{I}^2$, $\neg \neg \psi$ verir ve ${\to}\mathrm{I}^1$ formülü verir.
2. $[\varphi \leftrightarrow \neg \varphi]^1$ varsayın ve ${\wedge}\mathrm{E}$ ile $\varphi \to \neg \varphi$ ve $\neg \varphi \to \varphi$ elde edin. $[\varphi]^2$ içinden $\varphi \to \neg \varphi$, $\neg \varphi$ verir ve $\varphi$ ile $\bot$ elde ederiz; ${\to}\mathrm{I}^2$, $\neg \varphi$ verir. Sonra $\neg \varphi \to \varphi$, $\varphi$ verir ve $\neg \varphi$ türetiminin ikinci bir kopyası $\bot$ verir. ${\to}\mathrm{I}^1$, $\neg (\varphi \leftrightarrow \neg \varphi)$ verir.
3. $[\neg \varphi \wedge \neg \psi]^1$ varsayın. $\varphi \vee \psi$ üzerinde ${\vee}\mathrm{E}^{2, 3}$ kullanın: $[\varphi]^2$ durumunda ${\wedge}\mathrm{E}$, $\neg \varphi$ verir ve ${\to}\mathrm{E}$, $\bot$ verir; $[\psi]^3$ durumu $\neg \psi$ ile aynıdır. Sonra ${\to}\mathrm{I}^1$, $\neg (\neg \varphi \wedge \neg \psi)$ verir.

Hiçbir türetim RAA kullanmaz.
:::

::: solution exr:pnd-distributive
1. $\varphi \wedge (\psi \vee \chi)$ içinden ${\wedge}\mathrm{E}$, $\varphi$ ve $\psi \vee \chi$ verir. $\psi \vee \chi$ üzerinde ${\vee}\mathrm{E}^{1, 2}$ kullanın: $[\psi]^1$ içinden $\varphi$ ile ${\wedge}\mathrm{I}$, $\varphi \wedge \psi$ verir ve ${\vee}\mathrm{I}$ tikel evetlemeyi verir; $[\chi]^2$ durumu aynıdır. Tersine, $(\varphi \wedge \psi) \vee (\varphi \wedge \chi)$ üzerinde ${\vee}\mathrm{E}^{1, 2}$ kullanın: $[\varphi \wedge \psi]^1$ içinden ${\wedge}\mathrm{E}$, $\varphi$ ve $\psi$ verir, ${\vee}\mathrm{I}$, $\psi \vee \chi$ verir ve ${\wedge}\mathrm{I}$, $\varphi \wedge (\psi \vee \chi)$ verir; $[\varphi \wedge \chi]^2$ durumu aynıdır.
2. $\varphi \vee (\psi \wedge \chi)$ üzerinde ${\vee}\mathrm{E}^{1, 2}$ kullanın. $[\varphi]^1$ içinden ${\vee}\mathrm{I}$, $\varphi \vee \psi$ ve $\varphi \vee \chi$ verir ve ${\wedge}\mathrm{I}$ onları birleştirir. $[\psi \wedge \chi]^2$ içinden ${\wedge}\mathrm{E}$ ve ${\vee}\mathrm{I}$ aynı iki formülü verir. Tersine, ${\wedge}\mathrm{E}$, $\varphi \vee \psi$ ve $\varphi \vee \chi$ verir. $\varphi \vee \psi$ üzerinde ${\vee}\mathrm{E}^{1, 2}$ kullanın. $[\varphi]^1$ durumunda ${\vee}\mathrm{I}$, $\varphi \vee (\psi \wedge \chi)$ verir. $[\psi]^2$ durumunda $\varphi \vee \chi$ üzerinde ${\vee}\mathrm{E}^{3, 4}$ kullanın: $[\varphi]^3$ içinden ${\vee}\mathrm{I}$; $[\chi]^4$ içinden $[\psi]^2$ ile ${\wedge}\mathrm{I}$, $\psi \wedge \chi$ verir ve ${\vee}\mathrm{I}$ hedefi verir.
:::

::: solution exr:pnd-linear
$\theta = (\varphi \to \psi) \vee (\psi \to \varphi)$ yazın.

1. $\varphi \vee \neg \varphi$ üzerinde ${\vee}\mathrm{E}^{1, 2}$ kullanın. $[\varphi]^1$ durumunda ${\to}\mathrm{I}^3$ hiçbir şey kapatmadan $\psi \to \varphi$ verir ve ${\vee}\mathrm{I}$, $\theta$ verir. $[\neg \varphi]^2$ durumunda $[\varphi]^4$ içinden $\bot$, sonra ${\bot}\mathrm{E}$ ile $\psi$, sonra ${\to}\mathrm{I}^4$ ile $\varphi \to \psi$ elde edin ve ${\vee}\mathrm{I}$, $\theta$ verir. Bu, $\varphi \vee \neg \varphi \vdash \theta$ gösterir ve @prop:pnd-cut ile @prop:pnd-excluded-middle $\vdash \theta$ verir.
2. $[\neg \theta]^1$ varsayın. $[\varphi]^2$ içinden ${\to}\mathrm{I}^3$, $\psi \to \varphi$ verir, ${\vee}\mathrm{I}$, $\theta$ verir ve $\neg \theta$ ile $\bot$ elde ederiz; ${\to}\mathrm{I}^2$, $\neg \varphi$ verir. $[\varphi]^4$ ve $\neg \varphi$ ile $\bot$, sonra ${\bot}\mathrm{E}$ ile $\psi$ ve ${\to}\mathrm{I}^4$ ile $\varphi \to \psi$ elde edin. ${\vee}\mathrm{I}$, $\theta$ verir ve $\neg \theta$ ile $\bot$ elde ederiz. $\mathrm{RAA}^1$, $\theta$ verir.
3. Bu, herhangi iki önermeden birinin diğerini gerektirdiğini söyler; “yağmur yağıyor” ve “7 asaldır” gibi birbiriyle ilgisi olmayan iki önerme için bile. Mantıkta $\psi$ doğru olduğunda $\varphi \to \psi$, $\psi$ yanlış olduğunda $\psi \to \varphi$ doğrudur. Bu bölümdeki koşullu önerme, parçaları arasında bir bağ aramaz.
:::

::: solution exr:pnd-iff
1. $[\varphi \leftrightarrow \psi]^1$ içinden ${\wedge}\mathrm{E}$, $\varphi \to \psi$ ve $\psi \to \varphi$ verir, ${\wedge}\mathrm{I}$ onları ters sırayla birleştirir ve ${\to}\mathrm{I}^1$ formülü verir.
2. ${\wedge}\mathrm{E}$ dört koşullu önermeyi verir. $[\varphi]^1$ içinden iki ${\to}\mathrm{E}$ adımı $\psi$ ve $\chi$ verir ve ${\to}\mathrm{I}^1$, $\varphi \to \chi$ verir. Aynı biçimde $\chi \to \varphi$ elde edilir ve ${\wedge}\mathrm{I}$ onları birleştirir.
3. $\neg \varphi \to \neg \psi$ için: $[\neg \varphi]^1$ ve $[\psi]^2$ varsayın; $\psi \to \varphi$, $\varphi$ verir ve $\neg \varphi$ ile $\bot$ elde edilir; ${\to}\mathrm{I}^2$, $\neg \psi$ verir ve ${\to}\mathrm{I}^1$ koşullu önermeyi verir. $\neg \psi \to \neg \varphi$ için $\varphi \to \psi$'yi aynı biçimde kullanın ve ${\wedge}\mathrm{I}$ ile birleştirin. Hiçbir adım RAA kullanmaz.
:::

::: solution exr:pnd-fitch-to-tree
1. Ağaç $\vdash ((p \to q) \wedge (p \to r)) \to (p \to (q \wedge r))$ gösterir. $\alpha = (p \to q) \wedge (p \to r)$ yazın. ${\wedge}\mathrm{I}$'nin üstündeki iki dal
$$ \dfrac{\dfrac{[\alpha]^1}{p \to q}\ {\wedge}\mathrm{E} \quad [p]^2}{q}\ {\to}\mathrm{E} \qquad \dfrac{\dfrac{[\alpha]^1}{p \to r}\ {\wedge}\mathrm{E} \quad [p]^2}{r}\ {\to}\mathrm{E} $$
biçimindedir ve $q \wedge r$'nin altında ${\to}\mathrm{I}^2$ ve ${\to}\mathrm{I}^1$ gelir. 1. ve 2. satırlara ikişer kez başvurulduğu ve her biri iki yaprak verdiği için ağacın 9 satır için 11 düğümü vardır.
2. Yedi satır: 1 $\varphi \to (\psi \to \chi)$, varsayım; 2 $\varphi \wedge \psi$, varsayım; 3 $\varphi$, ${\wedge}\mathrm{E}$ 2; 4 $\psi \to \chi$, ${\to}\mathrm{E}$ 1, 3; 5 $\psi$, ${\wedge}\mathrm{E}$ 2; 6 $\chi$, ${\to}\mathrm{E}$ 4, 5; 7 $(\varphi \wedge \psi) \to \chi$, ${\to}\mathrm{I}$ [2, 6]. 1. satırın kutusu hiç kapatılmaz, çünkü varsayımı açık kalır. 2. satıra iki kez başvurulduğu için ağacın 8 düğümü vardır.
:::

::: solution exr:pnd-labels
1. Sonuç $D'$ olsun. $D$ üzerinde tümevarımla, bütün ikililer için aynı anda, $D'$'nün $D$'nin sonucuna sahip bir türetim olduğunu ve açık varsayımlarının $D$'ninkilerden $(\varphi, n)$ yerine $(\varphi, 0)$ konularak elde edildiğini ispatlarız. Tek düğümlü bir ağaç için iddia 1. adımla doğrudur. $D$ bir $R$ kuralı ve $D_i$ öncülleriyle bitsin. $R$, $i$. öncülde $\varphi$'yi $n$ etiketiyle kapatıyorsa, $D_i$ içindeki $(\varphi, n)$ yaprakları $D$ içinde açık değildir ve $D_i$ aynı kalır. Her diğer öncülde, $D$ içinde açık olan $(\varphi, n)$ yaprakları $D_i$ içinde de açıktır ve tümevarım hipotezi uygulanır. 2. adımın koşulu hâlâ sağlanır: hiçbir kural 0 etiketini taşımaz, bu yüzden yeni $(\varphi, 0)$ ikilileri hiçbir koşula takılmaz ve diğer ikililer değişmez.
2. 1\. maddenin ispatı, $D$ içinde hiçbir yerde bulunmayan herhangi bir yeni $m$ etiketi için $0$ yerine de çalışır. $L$, $D$'nin bütün etiketlerinden büyük etiketler olsun. $D$ üzerinde tümevarımla, $D$'yi $L$'den alınan, hepsi farklı kural etiketleriyle yeniden etiketler ve açık yaprakları olduğu gibi bırakırız. $D_i$ öncüllü bir $R$ kuralında $L$'yi $L_0, L_1, \dots, L_k$ sonsuz ayrık kümelerine bölün ve her $D_i$'yi $L_i$'den alınan etiketlerle yeniden etiketleyin. Sonra $R$ için $L_0$'dan yeni etiketler seçin, ${\vee}\mathrm{E}$ için iki farklı etiket. $R$, $i$. öncülde $\psi$'yi $n$ etiketiyle kapatıyorsa, $D_i$'nin açık $(\psi, n)$ yapraklarının etiketini, o etiketle 1. madde gereğince, $R$'nin yeni etiketine değiştirin. Sonuç, aynı sonuca ve aynı açık varsayımlara sahip bir türetimdir.
3. $R$, $n$ etiketli kural olsun ve bir $(\varphi, n)$ yaprağı, $R$'nin $n$ için adlandırdığı öncülde yer alsın. Başka hiçbir kural $n$ etiketini taşımaz, bu yüzden yaprakla $R$ arasındaki hiçbir kural ikiliyi kaldırmaz ve $R$ kaldırır. Tersine, $(\varphi, n)$ ikilisini yalnızca $n$ etiketli bir kural ve yalnızca adlandırdığı öncülde kaldırır, bu yüzden bu kural $R$ olmalıdır.
:::

::: solution exr:pnd-compute
1. Üç türetimin metinleri aşağıdadır. Denetleyici açık varsayımları sırasıyla $p \vee q$, hiçbiri ve $p \to (q \to r)$ olarak döndürür.
2. Açık yapraklara 0 etiketi verilip $q$'dan $p \vee q$'ya adım için `orI2` kullanılırsa, denetleyici 1'den 3'e kadar ağaçları reddeder. Mesajları “p varsayımı, q'yu kapatan 1 etiketini taşıyor”, “impE kuralı p'yi vermiyor” ve “orE kuralı p'yi vermiyor”dur. 4. ağacı, açık varsayımı $p$ olarak kabul eder ve boş listeyle `Derives` “p açık varsayımı listede yok” bildirir.
3. 18 düğüm. 1. satır H2'nin bir örneğidir ve @ex:pnd-h2 örneğindeki 10 düğümlü ağaca dönüşür. 2. ve 4. satırlar H1'in örnekleridir ve her biri 3 düğümlü ağaçlara dönüşür. 3. ve 5. satırlar birer ${\to}\mathrm{E}$ düğümü ekler. $[\varphi]^1$ ve ${\to}\mathrm{I}^1$ ile doğrudan türetimin 2 düğümü vardır.

```text
(orE 1 2 {q ∨ p} (hyp 0 {p ∨ q})
  (orI2 {q ∨ p} (hyp 1 {p})) (orI1 {q ∨ p} (hyp 2 {q})))

(impI 1 {((p → q) → p) → p} (raa 2 {p} (impE {⊥} (hyp 2 {¬p})
  (impE {p} (hyp 1 {(p → q) → p})
    (impI 3 {p → q} (botE {q} (impE {⊥} (hyp 2 {¬p}) (hyp 3 {p}))))))))

(impI 1 {(p ∧ q) → r} (impE {r}
  (impE {q → r} (hyp 0 {p → (q → r)}) (andE1 {p} (hyp 1 {p ∧ q})))
  (andE2 {q} (hyp 1 {p ∧ q}))))
```
:::

::: solution exr:pnd-deduce-bound
1. 2\. ve 3. durumlar, verilen türetimin her satırı için üç satır ekler. 1. durum ilk seferde beş satır ekler, sonra hiç eklemez, çünkü $\varphi \to \varphi$ satırına yeniden başvurulabilir. $c$ satır $\varphi$ varsayımıysa, $c \geq 1$ olduğunda sonuç $3(m - c) + 5 \leq 3m + 2$ satırdır, $c = 0$ olduğunda $3m$ satırdır. Sınıra, tek bir satır $\varphi$ varsayımı olduğunda ulaşılır.
2. On yedi satır, $3 \cdot 5 + 2$. 1'den 5'e kadar satırlar @ex:pnd-hilbert-identity örneğindeki $p \to p$ türetimidir. 6'dan 8'e kadar satırlar $p \to q$, H1 örneği $(p \to q) \to (p \to (p \to q))$ ve $p \to (p \to q)$'dur. 9'dan 11'e kadar satırlar H2 örneği $(p \to (p \to q)) \to ((p \to p) \to (p \to q))$, $(p \to p) \to (p \to q)$ ve $p \to q$'dur. 12'den 14'e kadar satırlar $q \to r$, $(q \to r) \to (p \to (q \to r))$ ve $p \to (q \to r)$'dir. 15'ten 17'ye kadar satırlar $(p \to (q \to r)) \to ((p \to q) \to (p \to r))$, $(p \to q) \to (p \to r)$ ve $p \to r$'dir. `Deduce` programı aynı satırları verir.
3. $m_j$, $j$ adım sonraki uzunluksa $m_j + 1 \leq 3 (m_{j-1} + 1)$ olur, bu yüzden $m_k \leq 3^k (m + 1) - 1$.
:::

::: solution exr:pnd-hilbert-all
1. @thm:pnd-deduction ispatı yalnızca H1, H2 ve modus ponens kullanır ve her aksiyomu 2. durumda ele alır. Yeni aksiyomlar birer aksiyomdur, bu yüzden aynı ispat çalışır.
2. $\Gamma \vdash_{\mathrm{H}} \varphi$ ise, @thm:pnd-hilbert-equivalent teoremindeki gibi her aksiyomu bir doğal çıkarım türetimiyle, her modus ponens adımını ${\to}\mathrm{E}$ ile değiştirin. Yeni aksiyomların kısa sezgici türetimleri vardır; sonuncusu için $[\varphi \to \chi]^1$, $[\psi \to \chi]^2$, $[\varphi \vee \psi]^3$ varsayın, $\varphi \vee \psi$ üzerinde ${\vee}\mathrm{E}$ kullanın, her durumda ${\to}\mathrm{E}$ uygulayın ve üç varsayımı kapatın. Tersine, @thm:pnd-hilbert-equivalent ispatındaki tümevarımı dört durumla genişletin. ${\wedge}\mathrm{I}$: $\Delta \vdash_{\mathrm{H}} \varphi$ ve $\Delta \vdash_{\mathrm{H}} \psi$ içinden $\varphi \to (\psi \to \varphi \wedge \psi)$ aksiyomu ve iki modus ponens adımı. ${\wedge}\mathrm{E}$ ve ${\vee}\mathrm{I}$: bir aksiyom ve bir adım. ${\vee}\mathrm{E}$: $\Delta \vdash_{\mathrm{H}} \varphi \vee \psi$, $\Delta \cup \{\varphi\} \vdash_{\mathrm{H}} \chi$ ve $\Delta \cup \{\psi\} \vdash_{\mathrm{H}} \chi$ elimizde. 1. madde $\Delta$'dan $\varphi \to \chi$ ve $\psi \to \chi$ verir ve son aksiyom ile üç adım $\chi$ verir.
:::

::: solution exr:pnd-cut-size
1. $k$ yaprağın her biri $D$'nin bir kopyası olur, bu yüzden sonucun $e - k + k d$ düğümü vardır.
2. $E_i$, $\alpha_i$ ve $p_{i-1}$ üzerinde ${\to}\mathrm{E}$'dir ve $p_{i-1} \to p_i$ verir, sonra ikinci bir $p_{i-1}$ yaprağıyla ${\to}\mathrm{E}$; 5 düğümü ve iki $p_{i-1}$ yaprağı vardır. $N_i$, $p_i$ türetiminin boyutu olsun. O zaman $N_1 = 5$ ve $N_i = 5 - 2 + 2 N_{i-1} = 2 N_{i-1} + 3$, bu yüzden $N_n + 3 = 2 (N_{n-1} + 3)$ ve $N_n = 2^{n+2} - 3$.
3. Önce başka açık varsayım olmadan $\alpha_i$'den $p_{i-1} \to p_i$ türetin: $\alpha_i$ ve $[p_{i-1}]^1$ içinden $p_{i-1} \to p_i$ elde edin, ikinci bir $[p_{i-1}]^1$ ile $p_i$ elde edin ve ${\to}\mathrm{I}^1$ 6 düğümde $p_{i-1} \to p_i$ verir. Sonra $p_{i-1}$ türetimiyle bir ${\to}\mathrm{E}$ adımı $p_i$ verir. Her adım 7 düğüm ekler ve $p_n$ türetiminin $7n + 1$ düğümü vardır. İki kez kullanılan formülü bir koşullu önermenin arkasına koymak, $p_{i-1}$ türetiminin tek bir kopyasını tutar.
:::

::: solution exr:pnd-peirce-em
1. $[(\varphi \to \psi) \to \varphi]^1$ varsayın ve $\varphi \vee \neg \varphi$ üzerinde ${\vee}\mathrm{E}^{2, 3}$ kullanın. $[\varphi]^2$ durumu $\varphi$ yaprağıdır. $[\neg \varphi]^3$ durumunda $[\varphi]^4$ içinden $\bot$, sonra ${\bot}\mathrm{E}$ ile $\psi$ ve ${\to}\mathrm{I}^4$ ile $\varphi \to \psi$ elde edin, 1. varsayım $\varphi$ verir. Sonra ${\to}\mathrm{I}^1$.
2. $[\neg \neg \varphi]^1$ varsayın ve $\varphi \vee \neg \varphi$ üzerinde ${\vee}\mathrm{E}^{2, 3}$ kullanın. $[\varphi]^2$ durumu yapraktır. $[\neg \varphi]^3$ durumunda ${\to}\mathrm{E}$, $\bot$ verir ve ${\bot}\mathrm{E}$, $\varphi$ verir. Sonra ${\to}\mathrm{I}^1$.
3. $\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$ ise $\Gamma \cup \mathrm{EM} \vdash \varphi$ olur ve @prop:pnd-excluded-middle ile @prop:pnd-cut, türetimin kullandığı $\mathrm{EM}$'nin sonlu sayıdaki üyesini kaldırır. Tersine, bir türetimin her $\mathrm{RAA}^n$ adımını, $\bot$'un $D$ türetiminden $\psi$'ye, $m$ yeni olmak üzere $m$ ve $n$ etiketli ${\vee}\mathrm{E}$ ile değiştirin:
$$ \dfrac{\psi \vee \neg \psi \qquad [\psi]^m \qquad \dfrac{D}{\psi}\ {\bot}\mathrm{E}}{\psi}\ {\vee}\mathrm{E}^{m, n} $$
Kural, $D$ içinde $\mathrm{RAA}^n$ ile aynı $\neg \psi$ yapraklarını kapatır ve $\psi \vee \neg \psi$ yaprağı açık kalır. Türetimler üzerinde tümevarımla sonuç, $\Gamma \cup \mathrm{EM}$'den $\varphi$'nin bir sezgici türetimidir.
:::

::: solution exr:pnd-glivenko-one
1. $[\neg (\neg \neg \varphi \to \varphi)]^1$ varsayın. $[\varphi]^2$ içinden ${\to}\mathrm{I}^3$ hiçbir şey kapatmadan $\neg \neg \varphi \to \varphi$ verir ve 1. varsayımla $\bot$ elde ederiz; ${\to}\mathrm{I}^2$, $\neg \varphi$ verir. $[\neg \neg \varphi]^4$ ve $\neg \varphi$ ile $\bot$, sonra ${\bot}\mathrm{E}$ ile $\varphi$ ve ${\to}\mathrm{I}^4$ ile $\neg \neg \varphi \to \varphi$ elde edin. 1. varsayımla $\bot$ elde ederiz ve ${\to}\mathrm{I}^1$ formülü verir.
2. $P$ Peirce formülü olsun ve $[\neg P]^1$ varsayın. $[\varphi]^2$ içinden ${\to}\mathrm{I}^3$ hiçbir şey kapatmadan $P$ verir, bu yüzden $\bot$ elde ederiz ve ${\to}\mathrm{I}^2$, $\neg \varphi$ verir. Şimdi $P$'yi @prop:pnd-peirce ispatındaki gibi, $[\neg \varphi]^2$ varsayımı yerine bu $\neg \varphi$ ile türetin: $[(\varphi \to \psi) \to \varphi]^4$ ve $\neg \varphi$'den ${\bot}\mathrm{E}$ ve ${\to}\mathrm{I}$ ile gelen $\varphi \to \psi$ içinden $\varphi$ elde edin; ${\to}\mathrm{I}^4$, $P$ verir. $\neg P$ ile $\bot$ elde ederiz ve ${\to}\mathrm{I}^1$, $\neg \neg P$ verir.
3. @exr:pnd-linear alıştırmasının 2. maddesindeki türetimi alın ve son adımı olan $\mathrm{RAA}^1$ yerine ${\to}\mathrm{I}^1$ koyun.

Her maddede hile aynıdır: değillenmiş hedeften $\neg \varphi$ türetin, sonra klasik türetimin RAA kullandığı yerde $\neg \varphi$'yi kullanın.
:::

::: solution exr:pnd-gentzen
1. $\neg$ bir bağlaç olarak alındığında NJ'de: $[\neg \varphi]^1$ ve $[\varphi]^2$ içinden ${\neg}\mathrm{E}$, $\bot$ verir ve ${\to}\mathrm{I}^2$ ve ${\to}\mathrm{I}^1$, $\neg \varphi \to (\varphi \to \bot)$ verir. $[\varphi \to \bot]^1$ ve $[\varphi]^2$ içinden ${\to}\mathrm{E}$, $\bot$ verir, ${\neg}\mathrm{I}^2$, $\neg \varphi$ verir ve ${\to}\mathrm{I}^1$, $(\varphi \to \bot) \to \neg \varphi$ verir. Böylece $\neg \varphi$ ve $\varphi \to \bot$ birbirinin yerine geçebilir ve ${\neg}\mathrm{I}$ ile ${\neg}\mathrm{E}$, $\varphi \to \bot$ için ${\to}\mathrm{I}$ ve ${\to}\mathrm{E}$ olur. NJ'nin diğer kuralları, bu bölümün RAA'sız kurallarıdır.
2. 1\. madde gereğince NK, ancak ve ancak $\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$ ise $\varphi$'yi $\Gamma$'dan türetir. @exr:pnd-peirce-em alıştırmasının 3. maddesi gereğince bu da ancak ve ancak $\Gamma \vdash \varphi$ ise geçerlidir.
3. $p \Rightarrow p$ aksiyomundan $\neg$ kuralı $\Rightarrow p, \neg p$ verir. $\neg p$ üzerinde $\vee$ kuralı $\Rightarrow p, p \vee \neg p$ verir ve $p$ üzerinde $\Rightarrow p \vee \neg p, p \vee \neg p$ verir. Daralma $\Rightarrow p \vee \neg p$ verir. $\neg$ adımı $p$'yi sağ tarafa taşır; $\vee$ kuralı onları birleştirene kadar orada $\neg p$'nin yanında kalmalıdır. Sağda en çok bir formül bulunan, yani Gentzen'in sezgici hesabı LJ'de, türetim ikinci adımında başarısız olur.
:::

::: solution exr:pnd-frege
1. $d \to (b \to a)$, $b$ ve $d$ içinden $d$, $d \to (b \to a)$, $b \to a$, $b$, $a$ satırları, iki modus ponens adımıyla bir Hilbert türetimidir. @thm:pnd-deduction üç kez uygulanınca $\vdash_{\mathrm{H}} (d \to (b \to a)) \to (b \to (d \to a))$ verir. İspatı yalnızca H1, H2 ve modus ponens kullanır.
2. $b \to a$, $a \to \bot$ ve $b$ içinden iki modus ponens adımı önce $a$, sonra $\bot$ verir. @thm:pnd-deduction teoremini üç kez kullanmak $(b \to a) \to ((a \to \bot) \to (b \to \bot))$ verir; bu, $\neg$'nin $\cdot \to \bot$ olarak okunduğu dördüncü aksiyomdur. $a$ ve $a \to \bot$ içinden bir adım $\bot$ verir ve iki kullanım $a \to ((a \to \bot) \to \bot)$ verir, bu da $a \to \neg \neg a$'dır.
3. Altı aksiyomun her biri Hilbert sisteminde türetilebilir: birinci, ikinci ve beşinci H1, H2 ve H3'ün örnekleridir, diğer üçü 1. ve 2. maddelerdir. Frege'nin aksiyomlarıyla bir türetimde her aksiyom satırını Hilbert türetimiyle değiştirin ve modus ponens adımlarını koruyun.
:::

::: solution exr:pnd-glivenko
1. İlk iddia için $[\neg \beta]^1$ varsayın. $[\alpha \to \beta]^2$ ve $[\alpha]^3$ içinden $\beta$, sonra $\bot$ elde edin; ${\to}\mathrm{I}^3$, $\neg \alpha$ verir ve $\neg \neg \alpha$, $\bot$ verir. ${\to}\mathrm{I}^2$, $\neg (\alpha \to \beta)$ verir ve $\neg \neg (\alpha \to \beta)$, $\bot$ verir. Sonra ${\to}\mathrm{I}^1$. İkincisi için $[\neg (\alpha \wedge \beta)]^1$ varsayın; $[\alpha]^2$ ve $[\beta]^3$ içinden $\alpha \wedge \beta$ ve $\bot$ elde edin; ${\to}\mathrm{I}^3$ ve $\neg \neg \beta$, $\bot$ verir; ${\to}\mathrm{I}^2$ ve $\neg \neg \alpha$, $\bot$ verir; sonra ${\to}\mathrm{I}^1$. Üçüncüsü için $[\bot]^1$ üzerinde ${\to}\mathrm{I}^1$, $\bot \to \bot$ verir, bu da $\neg \bot$'dur ve $\neg \neg \bot$, $\bot$ verir.
2. $\Gamma^{*} = \{\neg \neg \gamma : \gamma \in \Gamma\}$ yazın ve iddiayı, $D$'nin açık formüllerinin kümesi için, $D$ üzerinde tümevarımla ispatlayın. $\psi$ yaprağı $\neg \neg \psi \vdash_{\mathrm{i}} \neg \neg \psi$ verir. ${\to}\mathrm{E}$ ve ${\wedge}\mathrm{I}$ için 1. maddeyi kullanın. ${\wedge}\mathrm{E}$ ve ${\vee}\mathrm{I}$ için aynı yöntem $\neg \neg (\alpha \wedge \beta) \vdash_{\mathrm{i}} \neg \neg \alpha$ ve $\neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg (\alpha \vee \beta)$ verir. ${\bot}\mathrm{E}$ için 1. maddenin üçüncü iddiası $\bot$ verir ve ${\bot}\mathrm{E}$, $\neg \neg \psi$ verir. Öncülü $\beta$ ve kapatılan $\alpha$ olan ${\to}\mathrm{I}$ için hipotez $\Gamma^{*}, \neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg \beta$ verir, bu yüzden $\Gamma^{*} \vdash_{\mathrm{i}} \neg \neg \alpha \to \neg \neg \beta$. $\neg \neg (\alpha \to \beta)$'yi elde etmek için $[\neg (\alpha \to \beta)]^1$ varsayın. $[\beta]^2$ içinden ${\to}\mathrm{I}$, $\alpha \to \beta$ ve dolayısıyla $\bot$ verir, ${\to}\mathrm{I}^2$, $\neg \beta$ verir. $[\neg \alpha]^4$ ve $[\alpha]^5$ içinden $\bot$, sonra $\beta$, sonra ${\to}\mathrm{I}^5$ ile $\alpha \to \beta$ ve $\bot$ elde edin; ${\to}\mathrm{I}^4$, $\neg \neg \alpha$ verir. Sonra $\neg \neg \beta$ gelir ve $\neg \beta$ ile $\bot$ elde ederiz; ${\to}\mathrm{I}^1$ bitirir. $\alpha \vee \beta$ üzerinde sonucu $\chi$ olan ${\vee}\mathrm{E}$ için hipotez $\neg \neg (\alpha \vee \beta)$, $\neg \neg \alpha \to \neg \neg \chi$ ve $\neg \neg \beta \to \neg \neg \chi$ verir. $[\neg \chi]^1$ varsayın; $[\alpha \vee \beta]^2$'nin her durumunda $\alpha$, @ex:pnd-negation ile $\neg \neg \alpha$, sonra $\neg \neg \chi$ ve $\bot$ verir; böylece $\neg (\alpha \vee \beta)$ ve $\bot$ elde edilir ve ${\to}\mathrm{I}^1$, $\neg \neg \chi$ verir. Kapatılan $\neg \psi$ ile $\mathrm{RAA}$ için hipotez ve 1. madde $\Gamma^{*}, \neg \neg \neg \psi \vdash_{\mathrm{i}} \bot$ verir, bu yüzden $\Gamma^{*} \vdash_{\mathrm{i}} \neg \neg \neg \neg \psi$. @chk:pnd-classical sorusunun 1. maddesi, $\neg \psi$ formülü için, $\neg \neg \psi$ verir.
3. $\Gamma = \emptyset$ ile 2. madde şunu verir: $\vdash \varphi$ ise $\vdash_{\mathrm{i}} \neg \neg \varphi$. $p \vee \neg p$ için $\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$ verir, bu da @fig:pnd-raa içindeki sağ ağaçtır. @sec:pnd-classical, $p \vee \neg p$'nin kendisinin RAA olmadan türetilemediğini söyler, bu yüzden iki değilleme genel olarak kaldırılamaz.
:::
