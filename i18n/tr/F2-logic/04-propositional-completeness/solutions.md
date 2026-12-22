---
title: Çözümler
source: content/F2-logic/04-propositional-completeness/solutions.md
source_hash: "a665da62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:psc-soundness
1. $v(p) = 1$, $v(q) = 0$. O zaman $p \vee q$ ifadesinin değeri $1$, $p \wedge q$ ifadesinin değeri $0$ olur.
2. ${\bot}\mathrm{E}$ ve RAA durumları. İkisinde de sonuç, $v$ altında doğru olan bir $\bot$ öncülünden çıkardı ve ispat bunu $\overline{v}(\bot) = 0$ ile dışarıda bırakır.
3. $\overline{w}(p \vee \neg p) = \max(\tfrac{1}{2}, 0) = \tfrac{1}{2}$, bu yüzden $\neg (p \vee \neg p)$ formülünün değeri $0$ ve $\neg \neg (p \vee \neg p)$ formülünün değeri $1$ olur. Bu uyumludur: formül sezgici olarak türetilebilir ve @prop:psc-peirce-not-intuitionistic böyle bir formülün değerinin $1$ olduğunu söyler.
:::

::: answer chk:psc-consistent
1. Hayır. $p$ ve $p \to q$ öncüllerinden ${\to}\mathrm{E}$ ile $q$ çıkar; $q \to r$ ile $r$ çıkar; $\neg r$ ile $\bot$ çıkar.
2. İkisi de tutarsızsa, @prop:psc-consistent-iff önermesindeki 3. maddeden $\Gamma \vdash \neg \varphi$, 2. maddeden $\Gamma \vdash \varphi$ olur. O zaman ${\to}\mathrm{E}$ ile $\Gamma \vdash \bot$ çıkar. Bu, $\Gamma$ kümesinin tutarlı olmasıyla çelişir.
3. $\{p_0, \ p_0 \to p_1, \ p_1 \to p_2, \ p_2 \to p_3\}$ ve üç adım ${\to}\mathrm{E}$.
:::

::: answer chk:psc-maximal
1. 6\. madde gereğince $p \to q \notin \Gamma$, çünkü $p \in \Gamma$ ve $q \notin \Gamma$. $q \notin \Gamma$ olduğu için $q \to p \in \Gamma$. 3. madde gereğince $\neg q \in \Gamma$ ve 4. madde gereğince $p \wedge \neg q \in \Gamma$.
2. Hayır. Her $i$ için $p_i$ ya da $\neg p_i$ kümede bulunur, bu yüzden sonsuz çoklukta elemanı vardır.
3. 6\. adımdan sonraki küme $\{p \vee q, \neg p, q, r\}$ kümesidir ve $q \wedge r$ ile birlikte $p = 0$, $q = r = 1$ atamasıyla sağlanır. Bu yüzden $q \wedge r$ eklenir.
:::

::: answer chk:psc-completeness
1. Evet. Doğruluk lemması gereğince $\overline{v}(r) = 1$, dolayısıyla $\overline{v}((p \to q) \vee r) = 1$ olur ve doğruluk lemması yeniden uygulanınca formül $\Gamma^*$ kümesine girer.
2. 6\. madde. İspatında ${\to}\mathrm{I}$, ${\to}\mathrm{E}$ ve ${\bot}\mathrm{E}$ kuralları ile 3. madde kullanıldı; 3. maddenin ispatında da @prop:pnd-move-assumption kullanılmıştı.
3. $p \to (q \to p)$ bir totolojidir, bu yüzden türetilebilir. $(p \to q) \to p$ formülünün $p = 0$ için değeri $0$'dır, bu yüzden türetilemez.
:::

::: answer chk:psc-compactness
1. İkisi için de evet. $p_0 = 0$, $p_1 = 1$ ve $n \geq 2$ için $p_n = 0$ alın. O zaman $p_1 \to \neg p_2$ sağlanır. $n \geq 2$ için her $p_n \to \neg p_{n + 1}$ da $p_n = 0$ olduğundan sağlanır.
2. Hayır. $\{p, \neg p\}$ sağlanamaz ve formüllerinin her biri tek başına sağlanabilir. Kompaktlık, birden çok formül içerebilen, sonlu ve sağlanamaz bir alt küme verir.
3. 1\. maddede @prop:psc-consistent-iff önermesindeki 4. madde yoluyla, 2. maddede doğrudan. İkisi de @prop:pnd-finite-assumptions sonucuna dayanır.
:::

::: answer chk:psc-konig
1. Evet: bir dizginin başlangıç dilimi, dizgiden daha fazla $1$ sembolü içermez. En çok iki tane $1$ sembolü içeren her dizi sonsuz bir yoldur, örneğin $0, 0, 0, \dots$.
2. Arama $0$ düğümüne döner ve $01$ düğümünü ziyaret eder.
3. $p_{i, c}$ değişkenlerinin $p_0, p_1, \dots$ olarak yeniden adlandırılması gerekir ve Bölüm 1'de sayılabilir sonsuzlukta değişken vardır. @sec:psc-zorn bu koşulu kaldırır.
:::

## Alıştırmalar

::: solution exr:psc-not-derivable
Her durumda karşı model varsayımları sağlar ve sonuca $0$ değerini verir, bu yüzden sağlamlık bir türetimi dışarıda bırakır.

1. $p = 0$, $q = 1$: $p \to q = 1$, $\neg p = 1$, $\neg q = 0$.
2. $p = 0$, $q = 1$: $p \to q = 1$ ve $q \to p = 0$.
3. $p = 1$, $q = 0$: $\neg (p \wedge q) = 1$ ve $\neg p = 0$.
4. $p = 0$, $q = 1$, $r = 0$: $p \vee q = 1$, $p \to r = 1$, $r = 0$.
:::

::: solution exr:psc-consistent-sets
1. Tutarsız. $p \vee q$ üzerinde ${\vee}\mathrm{E}$: $[p]^1$ durumunda $\neg p$ ile ${\to}\mathrm{E}$, $\bot$ verir; $[q]^2$ durumunda $\neg q$ ile ${\to}\mathrm{E}$, $\bot$ verir.
2. Tutarsız. $p \vee q$ üzerinde ${\vee}\mathrm{E}$: $[p]^1$ varsayımından $p \to q$ ile ${\to}\mathrm{E}$, $q$ verir, $\neg q$ ile de $\bot$ verir; $[q]^2$ varsayımından $\neg q$ ile ${\to}\mathrm{E}$, $\bot$ verir.
3. Tutarlı: $n$ çift sayıysa $p_n = 1$, tek sayıysa $p_n = 0$.
4. Tutarlı: $p_0 = 1$ ve $n \geq 1$ için $p_n = 0$. O zaman $p_0 \to \neg p_1$ sağlanır ve öbür koşullu önermelerin öncülü yanlıştır.
:::

::: solution exr:psc-maximal-basic
1. Bir $\tau$ totolojisi için @cor:psc-strong-completeness gereğince $\vdash \tau$ olur, dolayısıyla $\Gamma \vdash \tau$ ve @prop:psc-maximal-properties önermesindeki 1. madde gereğince $\tau \in \Gamma$ olur.
2. 3\. madde gereğince $\varphi \notin \Gamma$, dolayısıyla 5. madde gereğince $\psi \in \Gamma$.
3. Ancak ve ancak $\varphi \wedge \psi \notin \Gamma$ ise $\neg (\varphi \wedge \psi) \in \Gamma$ olur (3. madde). Bu da ancak ve ancak $\varphi \notin \Gamma$ ya da $\psi \notin \Gamma$ ise geçerlidir (4. madde), o da ancak ve ancak $\neg \varphi \in \Gamma$ ya da $\neg \psi \in \Gamma$ ise geçerlidir (3. madde).
4. $\Gamma \setminus \{\varphi\}$, $\Gamma$ kümesinin alt kümesi olarak tutarlıdır. $\varphi$ elemanını içermez ve $\varphi$ eklenince tutarlı olan $\Gamma$ elde edilir. Bu yüzden maksimal değildir.
:::

::: solution exr:psc-completeness-converse
1. $\Gamma$ tutarlı olsun ve hiçbir atama onu sağlamasın. O zaman $\Gamma \models \bot$ olur, çünkü $\Gamma$'yı sağlayan atamalara ilişkin koşul hiçbir atama için geçerli değildir. Hipotez gereğince $\Gamma \vdash \bot$ olur ve bu yanlıştır.
2. $\Gamma \vdash \bot$ ise herhangi bir $\varphi$ alın: ${\bot}\mathrm{E}$ hem $\varphi$ hem $\neg \varphi$ verir. Tersine, $\neg \varphi = \varphi \to \bot$ ve $\varphi$ üzerinde ${\to}\mathrm{E}$, $\bot$ verir.
3. $\Gamma$ tutarsızsa ${\bot}\mathrm{E}$, $\varphi \wedge \neg \varphi$ verir. $\Gamma \vdash \varphi \wedge \neg \varphi$ ise ${\wedge}\mathrm{E}$ ve 2. madde $\Gamma \vdash \bot$ verir.
:::

::: solution exr:psc-iff-case
1. @prop:psc-maximal-properties önermesindeki 4. madde gereğince, ancak ve ancak $\varphi \to \psi \in \Gamma$ ve $\psi \to \varphi \in \Gamma$ ise $\varphi \leftrightarrow \psi \in \Gamma$ olur. 6. madde gereğince bu, ancak ve ancak ($\varphi \notin \Gamma$ ya da $\psi \in \Gamma$) ve ($\psi \notin \Gamma$ ya da $\varphi \in \Gamma$) olmasıyla, yani ikisinin de $\Gamma$ içinde olması ya da ikisinin de olmamasıyla eşdeğerdir.
2. Ancak ve ancak $\overline{v}(\varphi) = \overline{v}(\psi)$ ise $\overline{v}(\varphi \leftrightarrow \psi) = 1$ olur. Tümevarım hipotezi gereğince bu, ancak ve ancak $\varphi$, $\psi$ formüllerinin ikisinin de $\Gamma$ içinde olması ya da ikisinin de olmamasıyla, 1. madde gereğince de ancak ve ancak $\varphi \leftrightarrow \psi \in \Gamma$ olmasıyla eşdeğerdir.
:::

::: solution exr:psc-maximal-is-assignment
1. @lem:psc-truth-lemma gereğince, ancak ve ancak $\overline{v}(\varphi) = 1$ ise $\varphi \in \Gamma$ olur; bu da ancak ve ancak $\varphi \in \Gamma_v$ ise geçerlidir.
2. $v(p) \neq u(p)$ olsun, örneğin $v(p) = 1$ ve $u(p) = 0$. O zaman $p \in \Gamma_v$ ve $p \notin \Gamma_u$.
3. @def:psc-maximal-consistent tanımından sonra gösterildiği gibi her $\Gamma_v$ maksimal tutarlıdır. Dönüşüm 2. maddeyle birebir, 1. maddeyle örtendir.
:::

::: solution exr:psc-infinite-path
1. Bunlar $11$ içermeyen dizgilerdir, yani @fig:psc-binary-tree içindeki ağaçtır. Sonsuz yolları, yan yana iki $1$ sembolü içermeyen dizilerdir. Bunlardan sayılamaz çoklukta vardır.
2. Bir ağaç: $0^n 1^m$ dizgisinin başlangıç dilimi $k \leq n$ için $0^k$ ya da $j \leq m \leq n$ için $0^n 1^j$ biçimindedir. Ağaç sonsuzdur ve tek sonsuz yolu $0, 0, 0, \dots$ dizisidir: $n$. yerde $1$ olan bir yol yalnızca $1$ ile sürer ve $n$ yer daha sonra ağacı terk eder.
3. Ağaç değil: $10$ kümededir ve başlangıç dilimi olan $1$ kümede değildir.
4. Bir ağaç, çünkü koşul bütün başlangıç dilimleri üzerindedir. Sonsuz yolları, her başlangıç diliminde $1$ sayısının $0$ sayısından en çok bir fazla olduğu dizilerdir, örneğin $1, 0, 1, 0, \dots$ ve $0, 0, 0, \dots$.
:::

::: solution exr:psc-three-valued
1. $w(p) = \tfrac{1}{2}$, $w(q) = 1$ alın. O zaman $\neg p = 0$ ve $\neg q = 0$, dolayısıyla $\neg p \to \neg q = 1$. Ayrıca $q \to p = (1 \to \tfrac{1}{2}) = \tfrac{1}{2}$. Formülün değeri $1 \to \tfrac{1}{2} = \tfrac{1}{2}$ olur.
2. $a$ ve $b$ değerlerinden biri ötekinden büyük değildir, bu yüzden $a \to b = 1$ ya da $b \to a = 1$ olur ve en büyüğü $1$'dir. Sonuç çıkmaz: @prop:psc-peirce-not-intuitionistic yalnızca bir yönü verir. Gerçekte $(p \to q) \vee (q \to p)$ sezgici olarak türetilebilir değildir ve bunu Kripke modelleri gösterir [@vandalen2013].
3. $p = 0$ için $\neg p = 1$. $p = \tfrac{1}{2}$ ve $p = 1$ için $\neg p = 0$ ve $\neg \neg p = 1$. Bu yüzden değer her zaman $1$'dir. Bu formül de sezgici olarak türetilebilir değildir [@vandalen2013]. Üç değer bazı türetilemezlikleri gösterir ama hepsini gösteremez.
:::

::: solution exr:psc-finite-cover
Hiçbir atama $\Delta = \{\neg \varphi : \varphi \in \Gamma\}$ kümesini sağlamaz, çünkü her atama $\Gamma$ içindeki bir $\varphi$ formülünü doğru yapar. @thm:psc-compactness teoremindeki 1. madde gereğince, $\Delta$ kümesinin sonlu bir alt kümesi $\{\neg \varphi_1, \dots, \neg \varphi_k\}$ sağlanamazdır. Bu yüzden her atama bir $\varphi_i$ formülünü doğru yapar ve $\varphi_1 \vee \dots \vee \varphi_k$ bir totolojidir.
:::

::: solution exr:psc-konig-from-compactness
$T$ ağacının her $n$ uzunluğunda bir düğümü vardır: bütün düğümlerin uzunluğu $n$'den küçük olsaydı $T$ en çok $2^n - 1$ elemana sahip olurdu. $\Gamma$ kümesi, her $n$ için, $T$ içindeki $n$ uzunluklu $\sigma$ dizgileri üzerinden $p_\sigma$ formüllerinin tikel evetlemesini içersin; bu, sonlu ve boş olmayan bir tikel evetlemedir. Aynı uzunluktaki farklı $\sigma$, $\tau$ dizgileri için $\neg (p_\sigma \wedge p_\tau)$, $\sigma \notin T$ için $\neg p_\sigma$, her $\sigma$ ve $i \in \{0, 1\}$ için $p_{\sigma i} \to p_\sigma$ ekleyin. $\Gamma$ kümesinin sonlu bir alt kümesi en çok $N$ uzunluklu dizgilerden söz eder. $T$ içinde $N$ uzunluklu bir $\tau$ alın ve $p_\sigma$ değişkenini, ancak ve ancak $\sigma$ dizgisi $\tau$ dizgisinin başlangıç dilimiyse doğru yapın. Bu, alt kümeyi sağlar. Kompaktlık gereğince bir $v$ atamasıyla $\Gamma$ sağlanır. Her $n$ için $n$ uzunluklu tek bir $\sigma^{(n)}$ dizgisinin $p_{\sigma^{(n)}}$ değişkeni doğrudur ve bu dizgi $T$ içindedir. Son formüller $\sigma^{(n)}$ dizgisini $\sigma^{(n + 1)}$ dizgisinin başlangıç dilimi yapar, dolayısıyla bu dizgiler tek bir sonsuz yolun başlangıç dilimleridir.
:::

::: solution exr:psc-order-extension
1. $p_{x, x}$ formülleri yansıma özelliğini verir. $p_{x, y} \wedge p_{y, x} \to \bot$ formülleri antisimetriyi, üçüncü tür geçişkenliği, $p_{x, y} \vee p_{y, x}$ formülleri de bütünlüğü verir. $x \leq y$ için $p_{x, y}$ formülleri $x \preceq y$ sonucunu verir.
2. $Y$ kümesinin büyüklüğü üzerinde tümevarımla. Boş küme açıktır. Boş olmayan sonlu bir $Y$ kümesinin minimal bir $m$ elemanı vardır: $Y$ içinde kesin azalan bir zincir sonlu olduğundan, $m$'den başka hiçbir $y \in Y$ için $y \leq m$ olmaz. $Y \setminus \{m\}$ kümesini tümevarım hipotezi gereğince sıralayın ve $m$ elemanını başa koyun. $x \neq y$ ve $x \leq y$ ise $y \neq m$ olur; o zaman ya $x = m$ olup başa gelir ya da ikisi de $Y \setminus \{m\}$ içindedir ve oradaki sıralama $\leq$ bağıntısını içerir.
3. $\Gamma$ kümesinin sonlu bir $\Delta$ alt kümesi sonlu sayıda elemandan söz eder; bunların kümesi $Y$ olsun. 2. maddeyle $Y$ kümesini tam sıralayın ve $x$, $y \in Y$ olmak üzere $x$ elemanı $y$ elemanından önce gelir ya da ona eşitse $p_{x, y}$ değişkenini doğru yapın. $\Delta$ içindeki her formül yalnızca $Y$ elemanlarından söz eder, bu yüzden sağlanır. Kompaktlık gereğince $\Gamma$ sağlanabilirdir ve 1. madde tam sıralamayı verir.
:::

::: solution exr:psc-three-colors
$u \in V$ ve $c \in \{1, 2, 3\}$ için $p_{u, c}$ değişkenlerini alın. $\Gamma$ kümesi, her $u$ köşesi için $p_{u, 1} \vee p_{u, 2} \vee p_{u, 3}$ ve $c \neq d$ için $\neg (p_{u, c} \wedge p_{u, d})$ formüllerini, her $\{u, w\}$ ayrıtı ve her $c$ için de $\neg (p_{u, c} \wedge p_{w, c})$ formüllerini içersin. $\Gamma$ kümesini sağlayan bir atama her köşeye tek bir renk verir ve her ayrıtın uçlarında farklı renkler olur. $\Gamma$ kümesinin sonlu bir alt kümesi sonlu bir $W$ köşe kümesinden söz eder. Hipotez gereğince köşeleri arasındaki ayrıtlarla birlikte $W$ kümesini boyayın ve $W$ içindeki $u$ köşesi $c$ rengindeyse $p_{u, c}$ değişkenini doğru yapın. Bu, alt kümeyi sağlar. Kompaktlık gereğince $\Gamma$ sağlanabilirdir.
:::

::: solution exr:psc-interpolation
1. $v$, $\varphi$ formülünü sağlasın. $v(p) = 1$ ise $\varphi[\top/p]$ formülünün değeri, $\top$ değeri $1$ olduğundan, $\varphi$ formülünün $v$ altındaki değeri olan $1$'dir. $v(p) = 0$ ise aynısı $\varphi[\bot/p]$ için geçerlidir. Böylece $\models \varphi \to \varphi'$. Şimdi $v$, $\varphi[\top/p]$ formülünü sağlasın ve $v'$, $v'(p) = 1$ olması dışında $v$ ile aynı olsun. $p$ değişkeni $\varphi[\top/p]$ içinde bulunmadığından $v'$, $\varphi$ formülünü sağlar. Dolayısıyla $v'$, $\psi$ formülünü sağlar ve $p$ değişkeni $\psi$ içinde bulunmadığından $v$ de sağlar. $\varphi[\bot/p]$ durumu, $v'(p) = 0$ alınarak aynı biçimde ispatlanır.
2. Her adım $\psi$ içinde olmayan bir değişkeni kaldırır ve hiçbir değişken eklemez. $\models \varphi \to \varphi'$ ve $\models \varphi' \to \psi$ korunur. Son adımdan sonra değişkenleri $q_1, \dots, q_m$ arasında olan bir $\chi$ elde ederiz ve $\models$ bağıntısının geçişkenliğiyle $\models \varphi \to \chi$ ve $\models \chi \to \psi$ olur.
3. O zaman $\chi$ formülünün değişkeni yoktur, bu yüzden her atama altında aynı değeri alır. Değer $0$ ise $\varphi$ sağlanamazdır ve $\chi$ formülü $\bot$ ile denktir. Değer $1$ ise $\psi$ bir totolojidir ve $\chi$ formülü $\top$ ile denktir.
:::

::: solution exr:psc-rows
1. $\Delta_v = \{p_1^v, \dots, p_n^v\}$ yazın. Bölüm 3, $\neg \psi$ ifadesini $\psi \to \bot$ olarak, $\leftrightarrow$ bağlacını da $\to$ ve $\wedge$ ile okur, bu yüzden aşağıdaki durumlar bütün formülleri kapsar. Bir değişken için $p_i^v \in \Delta_v$. $\bot$ için $\bot^v = \neg \bot$ olur ve $[\bot]^1$ varsayımından ${\to}\mathrm{I}$ ile türetilir. $\psi \wedge \chi$ için: ikisi de doğruysa ${\wedge}\mathrm{I}$; $\psi$ yanlışsa $[\psi \wedge \chi]^1$ varsayın, ${\wedge}\mathrm{E}$ ve $\neg \psi$ ile ${\to}\mathrm{E}$ uygulayın, sonra ${\to}\mathrm{I}^1$. $\psi \vee \chi$ için: biri doğruysa ${\vee}\mathrm{I}$; ikisi de yanlışsa $[\psi \vee \chi]^1$ üzerinde ${\vee}\mathrm{E}$ iki durumda da $\bot$ verir ve ${\to}\mathrm{I}^1$ uygulanır. $\psi \to \chi$ için: $\chi$ doğruysa kapatılmış yaprağı olmayan ${\to}\mathrm{I}$ kullanın. $\psi$ yanlışsa $[\psi]^1$ ve $\neg \psi$ öncüllerinden $\bot$, ${\bot}\mathrm{E}$ ile de $\chi$ türetin, sonra ${\to}\mathrm{I}^1$ uygulayın. $\psi$ doğru ve $\chi$ yanlışsa $[\psi \to \chi]^1$ varsayın, $\chi$ ve sonra $\bot$ türetin ve ${\to}\mathrm{I}^1$ uygulayın.
2. Bir totoloji için her $v$ atamasında $\varphi^v = \varphi$ olur. $v$ ve $v'$ yalnızca $p_n$ değişkeninde farklı olsun. 1. madde $\Delta \cup \{p_n\} \vdash \varphi$ ve $\Delta \cup \{\neg p_n\} \vdash \varphi$ sonuçlarını verir; burada $\Delta = \{p_1^v, \dots, p_{n - 1}^v\}$. $p_n \vee \neg p_n$ üzerinde ${\vee}\mathrm{E}$ ve kesme ile $\Delta \vdash \varphi$ çıkar. $p_{n - 1}, \dots, p_1$ için tekrarlayarak $\vdash \varphi$ elde edin.
3. $p_1, \dots, p_n$ değişkenlerine yapılan $2^n$ atamanın her biri için bir tane.
:::

::: solution exr:psc-craig
1. $\gamma$, $p$ ve $\gamma'$ formüllerini sağlayan bir $v$ her iki kümeyi de sağlar, dolayısıyla $p \leftrightarrow p'$ formülünü ve böylece $p'$ formülünü sağlar.
2. $\gamma \wedge p$ formülünün değişkenleri $p, q_1, \dots, q_m$ ve $\gamma' \to p'$ formülünün değişkenleri $p', q_1, \dots, q_m$ değişkenleridir. @exr:psc-interpolation, $q_1, \dots, q_m$ değişkenlerinden oluşan ve $\models (\gamma \wedge p) \to \chi$ ile $\models \chi \to (\gamma' \to p')$ koşullarını sağlayan bir $\chi$ verir. İkincide $p'$ yerine $p$ koyun (@prop:plf-substitution); $\chi$ değişmez, bu yüzden $\models \chi \to (\gamma \to p)$. İkisi birlikte $\gamma \models p \to \chi$ ve $\gamma \models \chi \to p$ verir, dolayısıyla $\Gamma \models p \leftrightarrow \chi$.
3. İlk küme için $\chi = q_1 \wedge q_2$. İkinci küme, $p$ ve $q_1$ değişkenlerinden tek birinin doğru olduğunu söyler, bu yüzden $\chi = \neg q_1$.
:::

::: solution exr:psc-de-bruijn-erdos
1. $u \in V$ ve $c \leq k$ için $p_{u, c}$ değişkenlerini ve @exr:psc-three-colors alıştırmasındaki formülleri $k$ renkle alın. Hipotez gereğince sonlu bir alt küme sağlanabilirdir. Lindenbaum lemması yerine @thm:psc-lindenbaum-zorn kullanıldığında tamlık ispatı bu değişken kümesi için geçerlidir (@sec:psc-zorn). @thm:psc-compactness ispatı yalnızca tamlığı, sağlamlığı ve @prop:pnd-finite-assumptions sonucunu kullanır, bu yüzden o da geçerlidir. Böylece küme sağlanabilirdir ve sağlayan bir atama bir boyamadır.
2. $G$ çizgesinin köşeleri $\mathbb{N}$ olsun ve herhangi iki köşe arasında bir ayrıt bulunsun. $n$ köşeli sonlu bir alt çizgenin $n$ renkle boyaması vardır. $G$ çizgesinin $k$ renkle bir boyaması, $0, \dots, k$ köşelerinden ikisine aynı rengi verirdi ve bu iki köşe bir ayrıtla birleşiktir.
3. Bu, bu çizge için 1. maddenin karşıt tersidir. $k = 2$ için kenar uzunluğu $1$ olan bir üçgenin üç köşesini alın. Herhangi ikisi bir ayrıtla birleşiktir, bu yüzden üç renk gerekir.
:::

::: solution exr:psc-post
1. $\varphi^\circ$ formülünün değişkeni yoktur, bu yüzden değeri her atama altında aynıdır. Bu değer $\overline{v}(\varphi)$ değeridir, çünkü $\top$ ve $\bot$, yerine geçtikleri değişkenlere $v$ tarafından verilen $1$ ve $0$ değerlerini alır. Dolayısıyla değer $0$'dır.
2. $\neg \varphi^\circ$ bir totolojidir, bu yüzden @cor:psc-strong-completeness gereğince $\vdash \neg \varphi^\circ$ olur. Yeni sistemde $\varphi^\circ$ varsayımsız bir yapraktır ve ${\to}\mathrm{E}$, $\bot$ verir. Sonra ${\bot}\mathrm{E}$ her formülü türetir.
:::

::: solution exr:psc-compute-branch
1. $r$, $q$, $p$ sırasında arama, $12$ düğümden sonra aynı $p = 0$, $q = 1$, $r = 1$ atamasını bulur. $p$, $q$, $r$ sırasında $6$ düğüm yetmişti. $p \vee q$ ve $\neg p$ formülleri son değişken olan $p$ değişkenini içerir, bu yüzden $3$. derinliğe kadar hiçbir düğümü kesmezler.
2. $p_1, \dots, p_n$ sırasında arama $31$, $511$, $8191$ ve $131071$ düğüm ziyaret eder, yani $2^{n + 1} - 1$. Her formül $p_n$ değişkenini içerir, bu yüzden $n$. derinliğin üstünde hiçbir düğüm kesilmez. Arama $1$'den önce $0$'ı dener ve bütün değerleri $1$ olan tek sağlayan atama son yapraktır. $p_n, \dots, p_1$ sırasında $9$, $17$, $25$ ve $33$ düğüm ziyaret eder, yani $2n + 1$. $p_n = 0$ düğümü $p_n$ formülüyle hemen kesilir. Ondan sonra her derinlikte $0$ değeri bir $p_n \to p_i$ formülüyle kesilir ve $1$ değeri sürer.
:::
