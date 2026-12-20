---
title: Vektör alanları ve Poincaré-Hopf teoremi
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/06-ggb-poincare-hopf.md
source_hash: "65f998f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dünya üzerinde her an her yerde rüzgârın bir yönü ve bir hızı vardır. Rüzgârın hiç esmediği bir yer her zaman var mıdır? Cevap evet ve nedeni $\chi(S^2) = 2$ sayısıdır. Simit biçimli bir gezegende rüzgâr her yerde aynı anda esebilirdi. Bu kısım bunun nedenini açıklıyor. Araç, bir vektör alanının sıfırının indeksidir. Bu, alanın sıfırın çevresinde nasıl döndüğünü sayan bir tam sayıdır. Teorem, bu sayıların toplamının $\chi(S)$ olduğunu söyler.

## Düzlemde sıfırlar

Önce @fig:ggb-indices içinde çizilen düzlemdeki dört alana bakın. $(r\cos t, r\sin t)$ çemberi üzerinde orijin etrafında saat yönünün tersine bir kez dolaşın ve alanın yönünü izleyin.

1. $(x, y)$ alanı orijinden dışarı doğru bakar. Çember üzerinde $r(\cos t, \sin t)$ olur ve saat yönünün tersine bir kez döner.
2. $(-y, x)$ alanı orijinin çevresinde döner. Çember üzerinde $r(-\sin t, \cos t) = r(\cos(t + \frac{\pi}{2}), \sin(t + \frac{\pi}{2}))$ olur ve o da saat yönünün tersine bir kez döner.
3. $(x, -y)$ alanı bir eyerdir. Çember üzerinde $r(\cos t, -\sin t) = r(\cos(-t), \sin(-t))$ olur ve saat yönünde bir kez döner.
4. $(x^2 - y^2, \ 2xy)$ alanı, $z = x + iy$ için $z^2$'dir. Çember üzerinde $r^2(\cos 2t, \sin 2t)$ olur ve saat yönünün tersine iki kez döner.

Dönüş sayısı, alanın çizdiği kapalı eğrinin $\mathbf{0}$ etrafındaki [[winding-number|dolanım sayısı]]dır (@def:winding-number). $0 \le t \le 2\pi$ için $(\cos nt, \sin nt)$ eğrisinde @eq:li-winding, $\frac{1}{2\pi}\int_0^{2\pi} n\,dt = n$ verir. Böylece dört sıfırın indeksleri $1$, $1$, $-1$ ve $2$'dir.

::: figure fig:ggb-indices {fig=g3-ggb-indices width=1.0}
Orijinde sıfırı olan, düzlemdeki dört vektör alanı: $(x, y)$, $(-y, x)$, $(x, -y)$ ve $(x^2 - y^2, 2xy)$. Kesikli çember üzerinde alanın birkaç oku daha koyu çizilmiştir. Nokta çember üzerinde saat yönünün tersine bir kez dolaşırken alan $1$, $1$, $-1$ ve $2$ kez döner. Bunlar sıfırların indeksleridir.
:::

## Bir yüzeyde indeks

Yönlendirilmiş $S$ yüzeyi üzerinde bir [[vector-field|vektör alanı]], her $\mathbf{p}$ için $\mathbf{w}(\mathbf{p}) \in T_{\mathbf{p}}S$ olan, $S$'den $\mathbb{R}^3$'e giden pürüzsüz bir $\mathbf{w}$ dönüşümüdür. Pürüzsüz olmak, her $\mathbf{x}$ haritası için $\mathbf{w} \circ \mathbf{x}$'in pürüzsüz olması demektir. $\mathbf{w}$'nin bir $\mathbf{p}$ sıfırı, $\mathbf{p}$'nin başka sıfır içermeyen bir komşuluğu varsa yalıtılmıştır.

Bir yüzeyde dönüşleri saymak için sabit bir yön yoktur, bu yüzden pozitif bir haritanın $\mathbf{e}_1$, $\mathbf{e}_2$ çatısını kullanırız (@eq:lgb-frame). $\mathbf{x} \colon U \to S$ pozitif bir harita olsun. Alan, $U$'dan $\mathbb{R}^2$'ye giden şu pürüzsüz dönüşümü verir:
$$ \mathbf{c}(u, v) = \big( \mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2 \big) \quad \text{şu noktada: } \mathbf{x}(u, v) , $$ {#eq:ggb-components}
Bu dönüşüm, $\mathbf{w}$'nin sıfırlarında ve yalnızca orada $\mathbf{0}$'dır.

::: definition def:ggb-index (Bir sıfırın indeksi)
$\mathbf{p}$, yönlendirilmiş bir yüzey üzerindeki $\mathbf{w}$ vektör alanının yalıtılmış bir sıfırı olsun. $\mathbf{x} \colon U \to S$, $\mathbf{x}(\mathbf{q}) = \mathbf{p}$ olan pozitif bir harita olsun. $r > 0$ o kadar küçük olsun ki $\mathbf{q}$ merkezli $r$ yarıçaplı kapalı daire $U$ içinde kalsın ve başka sıfır içermesin. $0 \le t \le 2\pi$ için $\boldsymbol{\beta}_r(t) = \mathbf{q} + r(\cos t, \sin t)$ olsun. Şu dolanım sayısına $\mathbf{w}$'nin $\mathbf{p}$ noktasındaki **indeks**i (index) denir:
$$ I_{\mathbf{p}}(\mathbf{w}) = w(\mathbf{c} \circ \boldsymbol{\beta}_r, \mathbf{0}) . $$ {#eq:ggb-index}
:::

@thm:winding-integer gereğince bu bir tam sayıdır. $\mathbf{p}$ etrafında saat yönünün tersine bir kez dolaşırken $\mathbf{w}$'nin çatıya göre kaç kez döndüğünü sayar. $\mathbf{w}(\mathbf{p}) \ne \mathbf{0}$ olan bir $\mathbf{p}$ noktasında aynı sayı $0$'dır, çünkü küçük $r$ için $\mathbf{c} \circ \boldsymbol{\beta}_r$ eğrisi, $\mathbf{c}(\mathbf{q}) \ne \mathbf{0}$ yakınında, $\mathbf{0}$ içermeyen bir açık yarı düzlemde kalır (@prop:li-winding-rules). Tanım bir harita, bir çatı ve bir yarıçap kullanır. Sonraki sonuçlar indeksin bunlara bağlı olmadığını gösterir.

$\mathbf{c} = (c_1, c_2)$ yazın. $\mathbf{c} \ne \mathbf{0}$ olan yerlerde şunları tanımlayın:
$$ P = \frac{c_1 \, \partial_u c_2 - c_2 \, \partial_u c_1}{c_1^2 + c_2^2} , \qquad Q = \frac{c_1 \, \partial_v c_2 - c_2 \, \partial_v c_1}{c_1^2 + c_2^2} . $$
Zincir kuralı gereğince, $U$ içindeki kapalı bir $\boldsymbol{\beta}$ eğrisi boyunca $P\,du + Q\,dv$ formunun eğrisel integrali, @eq:li-winding eşitliğindeki formun $\mathbf{c} \circ \boldsymbol{\beta}$ boyunca eğrisel integralidir, yani $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$'dır. $\mathbf{c} \ne \mathbf{0}$ olan her noktanın yakınında $\mathbf{c}/\lVert \mathbf{c} \rVert$ dönüşümünün pürüzsüz bir $\psi$ açı fonksiyonu vardır ve $P = \psi_u$, $Q = \psi_v$ olur. Böylece $Q_u - P_v = \psi_{vu} - \psi_{uv} = 0$.

::: lemma lem:ggb-index-region (Basit bir bölgenin içindeki sıfırlar)
$\mathbf{x} \colon U \to S$ pozitif bir harita olsun. $R = \mathbf{x}(D)$, bu haritada, pozitif yönlendirilmiş sınırı $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ olan basit bir bölge olsun. $\mathbf{w}$, $\boldsymbol{\alpha}$ üzerinde sıfırı olmayan ve $R$ içinde $\mathbf{p}_j = \mathbf{x}(\mathbf{q}_j)$ olan sonlu sayıda $\mathbf{p}_1, \dots, \mathbf{p}_k$ sıfırı bulunan bir vektör alanı olsun. $\boldsymbol{\alpha}$ boyunca $\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert$ alın ve yay uzunluğu $s$ olsun. O zaman:

1. $w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) = \sum_{j=1}^{k} w(\mathbf{c} \circ \boldsymbol{\beta}_j, \mathbf{0})$. Burada $\boldsymbol{\beta}_j$, $\mathbf{q}_j$ etrafında saat yönünün tersine dolaşılan, kapalı dairesi $\boldsymbol{\beta}$'nın içinde kalan ve başka sıfır içermeyen bir çemberdir;
2. $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) = \displaystyle\oint_{\boldsymbol{\alpha}} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_R K\,dA$.
:::

::: proof
1. Çemberleri, kapalı daireleri birbirine değmeyene kadar küçültün. $D'$, $D$'den çemberlerin içlerinin çıkarılmasıyla elde edilen küme olsun. $P$ ve $Q$ fonksiyonları, $D'$'yü içeren bir açık kümede, yani sıfırları çıkarılmış $U$ üzerinde, $C^1$ sınıfındadır. Green teoremi (@thm:green-general) şunu verir:
$$ \oint_{\boldsymbol{\beta}} P\,du + Q\,dv - \sum_{j=1}^{k} \oint_{\boldsymbol{\beta}_j} P\,du + Q\,dv = \iint_{D'} (Q_u - P_v)\,du\,dv = 0 , $$
çünkü çemberler $\partial D'$ içinde saat yönünde dolaşılır. $2\pi$'ye bölün. Daha büyük olabilecek, ilk seçtiğimiz çemberler için aynı akıl yürütmeyi büyük ve küçük çember arasındaki bölgeye uygulayın. Her çember aynı dolanım sayısını verir.
2. $\psi$, $\mathbf{u}$'nun $\mathbf{e}_1$'e göre bir açısı olsun ve bütün $\boldsymbol{\alpha}$ kapalı eğrisi boyunca sürekli seçilsin. Köşelerde de süreklidir, çünkü $\mathbf{u}$ eğrinin teğeti değil, $S$ üzerinde bir alandır. Toplam değişimi $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$'dır. @eq:lgb-frame-derivative gereğince her kenarda $[D\mathbf{u}/ds] = \psi' + a\,u' + b\,v'$ olur. Kenarlar üzerindeki integralleri toplayın. $\psi'$ terimleri $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$ verir. $a$ ve $b$ fonksiyonları, $D$'yi içeren $U$ üzerinde pürüzsüzdür. Bu yüzden Green teoremi ve @eq:lgb-frame-curvature şunu verir:
$$ \oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_D (b_u - a_v)\,du\,dv = -\iint_R K\,dA , $$
Bu, @thm:lgb-gauss-bonnet ispatındaki gibidir. Böylece $\oint [D\mathbf{u}/ds]\,ds = 2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) - \iint_R K\,dA$.
:::

::: proposition prop:ggb-index-independent (İndeks iyi tanımlıdır)
$I_{\mathbf{p}}(\mathbf{w})$ indeksi, $r$ yarıçapına ya da pozitif $\mathbf{x}$ haritasına bağlı değildir.
:::

::: proof
Yarıçap: @lem:ggb-index-region lemmasının 1. maddesi, $D$ büyük yarıçaplı daire ve $k = 1$ için, iki çemberin aynı dolanım sayısını verdiğini söyler.

Harita: $\mathbf{x}$ ve $\mathbf{y}$, $\mathbf{x}(\mathbf{q}) = \mathbf{y}(\mathbf{q}') = \mathbf{p}$ olan pozitif haritalar olsun. $r$'yi o kadar küçük seçin ki, $\mathbf{q}'$ merkezli $r$ yarıçaplı kapalı $\bar{B}$ dairesi için $R = \mathbf{y}(\bar{B})$, $\mathbf{x}$'in görüntüsü içinde kalsın ve $\mathbf{p}$'den başka sıfır içermesin. $\mathbf{x}^{-1} \circ \mathbf{y}$ bir difeomorfizmadır. Çemberi basit bir kapalı $\boldsymbol{\beta}$ eğrisine, açık daireyi de sınırı $\boldsymbol{\beta}$ olan bağlantılı bir açık kümeye, yani $\boldsymbol{\beta}$'nın içine götürür (@thm:jordan-curve). Böylece $R$ her iki haritada da basit bir bölgedir. Pozitif yönlendirilmiş sınırı $\boldsymbol{\alpha}$ iki harita için aynıdır, çünkü $\mathbf{N} \times \boldsymbol{\alpha}'$'nün $R$'nin içine baktığı eğridir (@sec:ggb-triangulations). $\mathbf{x}$ haritası için @lem:ggb-index-region lemmasının 1. maddesi, $\boldsymbol{\beta}$ boyunca dolanım sayısının $\mathbf{x}$'te hesaplanan indeks olduğunu, 2. maddesi de bunun $2\pi$ katının şu ifade olduğunu söyler:
$$ \oint_{\boldsymbol{\alpha}} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_R K\,dA . $$
$\mathbf{y}$ haritası ve çember için 2. madde, $\mathbf{y}$'de hesaplanan indeksin $2\pi$ katını aynı ifade olarak verir. Bu ifade bir haritadan söz etmez. Dolayısıyla iki indeks aynıdır.
:::

## Teorem

Bir alanın indekslerinin toplamı alana bağlı değildir. Bu sonuca **Poincaré-Hopf teoremi** (Poincaré-Hopf theorem) denir.

::: theorem thm:ggb-poincare-hopf (Poincaré-Hopf teoremi)
$S$ kompakt yönlendirilmiş bir yüzey, $\mathbf{w}$ da $S$ üzerinde sıfırları yalıtılmış olan bir vektör alanı olsun. O zaman $\mathbf{w}$'nin sonlu sayıda $\mathbf{p}_1, \dots, \mathbf{p}_k$ sıfırı vardır ve
$$ \sum_{j=1}^{k} I_{\mathbf{p}_j}(\mathbf{w}) = \chi(S) . $$ {#eq:ggb-poincare-hopf}
:::

::: proof
Sonsuz sayıda sıfır olsaydı, kompakt $S$ kümesinde bir yığılma noktaları olurdu. $\mathbf{w}$ sürekli olduğu için bu nokta bir sıfırdır ve yalıtılmış değildir. Demek ki sıfırlar sonludur.

@thm:ggb-triangulations-exist gereğince, her sıfırın bir ayrıt üzerinde değil, bir üçgenin içinde kaldığı bir $T_1, \dots, T_F$ üçgenlemesi vardır. Her üçgen pozitif bir haritada basit bir bölgedir ve $\mathbf{w}$'nin sınırında sıfırı yoktur. @lem:ggb-index-region ve @prop:ggb-index-independent gereğince her $i$ için şu eşitlik geçerlidir:
$$ 2\pi \sum_{\mathbf{p}_j \in T_i} I_{\mathbf{p}_j}(\mathbf{w}) = \oint_{\partial T_i} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_{T_i} K\,dA $$
Burada $\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert$'dir. Bu $F$ denklemi toplayın. Her sıfır tek bir üçgenin içindedir, bu yüzden sol taraflar bütün indekslerin toplamının $2\pi$ katını verir. Her ayrıt iki üçgenin içindedir ve bu üçgenler ayrıttan ters yönlerde geçer. $\tilde{\boldsymbol{\alpha}}(s) = \boldsymbol{\alpha}(\ell - s)$ ve $\tilde{\mathbf{u}}(s) = \mathbf{u}(\ell - s)$ ise $\tilde{\mathbf{u}}' = -\mathbf{u}'$ olur ve @eq:lgb-algebraic gereğince $[D\tilde{\mathbf{u}}/ds] = -[D\mathbf{u}/ds]$ çıkar. Böylece eğrisel integraller ikişerli olarak birbirini götürür. $K$'nin integralleri toplanınca $\iint_S K\,dA$ elde edilir ve bu, @thm:ggb-gauss-bonnet gereğince $2\pi\chi(S)$'dir.
:::

İspat, Gauss-Bonnet teoreminin iki tarafının nasıl buluştuğunu gösterir. Üzerinde sıfır olmayan bir üçgende vektör alanı, içerideki eğriliğin dayattığı kadar çatıya göre döner. Sıfırlar, alanın farkı kapatmak zorunda kaldığı yerlerdir. Düzlemde çatı sabittir, $K = 0$'dır ve @lem:ggb-index-region lemmasının 1. maddesi, büyük bir eğri boyunca dolanım sayısının içerideki indekslerin toplamı olduğu bilinen kuralıdır.

Sonraki teoreme **tüylü top teoremi** (hairy ball theorem) denir: bir topun tüylerini, tüylerin dik durduğu bir tepe noktası olmadan düz taramak mümkün değildir.

::: theorem thm:ggb-hairy-ball (Tüylü top teoremi)
$S$, $\chi(S) \ne 0$ olan kompakt yönlendirilmiş bir yüzey olsun, örneğin küreye difeomorf bir yüzey. O zaman $S$ üzerindeki her vektör alanının bir sıfırı vardır.
:::

::: proof
$\mathbf{w}$'nin sıfırı olmasaydı sıfırları yalıtılmış olurdu, çünkü hiç sıfır yoktur ve @eq:ggb-poincare-hopf $0 = \chi(S)$ olarak okunurdu.
:::

Yani Dünya üzerinde rüzgârın hiç esmediği bir yer her zaman vardır ve düz taranmış tüylerle kaplı bir topun bir yerinde bir girdap bulunur. Cinsi $g \ge 2$ olan kompakt bir yüzeyde $\chi(S) < 0$'dır. Onun üzerindeki her alanın da sıfırları vardır ve bunlar yalıtılmışsa en az birinin indeksi negatiftir.

## Örnekler

::: example ex:ggb-sphere-field (Küre üzerinde tek sıfırlı bir alan)
$\mathbf{x}(u, v) = (2u, \ 2v, \ 1 - u^2 - v^2)/(1 + u^2 + v^2)$, birim kürenin güney kutbundan stereografik haritası olsun, $\mathbf{x}(0, 0) = \mathbf{n} = (0, 0, 1)$ olsun. $\mathbf{y}(s, t) = (2s, \ 2t, \ s^2 + t^2 - 1)/(1 + s^2 + t^2)$ de kuzey kutbu $\mathbf{n}$'den alınan harita olsun. O zaman $(u, v) = (s, t)/(s^2 + t^2)$ iken $\mathbf{y}(s, t) = \mathbf{x}(u, v)$ olur. $S^2 \setminus \{\mathbf{n}\}$ üzerinde $\mathbf{w} = \mathbf{y}_s$ ve $\mathbf{w}(\mathbf{n}) = \mathbf{0}$ olsun. Bu alanın $\mathbf{n}$'den başka sıfırı yoktur ve @fig:ggb-sphere-field içindeki resim onu gösteriyor.

Zincir kuralı gereğince $\mathbf{y}_s = \mathbf{x}_u \, \partial_s u + \mathbf{x}_v \, \partial_s v$ olur ve $\rho^2 = s^2 + t^2$ için $\partial_s u = (t^2 - s^2)/\rho^4$ ile $\partial_s v = -2st/\rho^4$ buluruz. $s = u/(u^2 + v^2)$ ve $t = v/(u^2 + v^2)$ ile $u$, $v$ değişkenlerinde bunlar $v^2 - u^2$ ve $-2uv$ olur. Böylece $\mathbf{x}$ haritasında şu eşitlik geçerlidir:
$$ \mathbf{w} = (v^2 - u^2)\,\mathbf{x}_u - 2uv\,\mathbf{x}_v , $$
Bu ifade $(0, 0)$ yakınında, yani $\mathbf{n}$'de de pürüzsüzdür. $\mathbf{x}$ haritası dış normal için pozitiftir ve izotermaldir; $\lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = \lambda = 2/(1 + u^2 + v^2)$ ve $\mathbf{x}_u \cdot \mathbf{x}_v = 0$ (@prop:lgb-hemisphere). Böylece $\mathbf{e}_1 = \mathbf{x}_u/\lambda$, $\mathbf{e}_2 = \mathbf{x}_v/\lambda$ olur ve şu eşitlik çıkar:
$$ \mathbf{c} = -\lambda\,(u^2 - v^2, \ 2uv) . $$
$(r\cos\tau, r\sin\tau)$ çemberi üzerinde bu, $-\lambda r^2(\cos 2\tau, \sin 2\tau) = \lambda r^2(\cos(2\tau + \pi), \sin(2\tau + \pi))$ olur ve iki kez döner. Böylece @thm:ggb-poincare-hopf teoreminin söylediği gibi $I_{\mathbf{n}}(\mathbf{w}) = 2 = \chi(S^2)$.
:::

::: figure fig:ggb-sphere-field {fig=g3-ggb-sphere-field width=0.9}
@ex:ggb-sphere-field örneğindeki $\mathbf{w}$ alanı, birim küre üzerinde. Akış çizgileri kuzey kutbu $\mathbf{n}$'den geçen çemberlerdir ve hepsi orada tek bir yöne teğettir. Tek sıfır $\mathbf{n}$'dedir ve indeksi $2$'dir. Solda: küre yandan görülüyor. Sağda: alan $\mathbf{n}$ yakınında $\mathbf{x}$ haritasında görülüyor; orada pozitif bir çarpanla $-(u^2 - v^2, 2uv)$'dir.
:::

::: example ex:ggb-torus-field (Simit üzerinde sıfırı olmayan alanlar)
$\mathbf{x}(u, v) = ((a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v)$ dönel simidinde $\mathbf{w} = \mathbf{x}_u$ alanı paralellere teğettir ve $\lVert \mathbf{x}_u \rVert = a + r\cos v > 0$'dır. Yani @fig:ggb-torus-field içindeki resmin gösterdiği gibi sıfırı yoktur. Meridyenler boyunca uzanan ve $\lVert \mathbf{x}_v \rVert = r$ olan $\mathbf{x}_v$ alanının da sıfırı yoktur. Bu, $\chi = 0$ ile uyuşur: hiç sıfır üzerinden alınan toplam $0$'dır.
:::

::: figure fig:ggb-torus-field {fig=g3-ggb-torus-field width=0.9}
Dönel simit üzerinde sıfırı olmayan iki alan: paraleller boyunca $\mathbf{x}_u$ alanı (solda) ve meridyenler boyunca $\mathbf{x}_v$ alanı (sağda).
:::

::: example ex:ggb-height-gradient (Küre üzerinde yüksekliğin gradyanı)
Birim küre üzerinde $\mathbf{w}$, $\mathbf{e}_3 = (0, 0, 1)$ vektörünün $S^2$'ye teğet olan kısmı olsun, yani $\mathbf{w}(\mathbf{p}) = \mathbf{e}_3 - p_3\,\mathbf{p}$. Küre boyunca yukarı, kuzey kutbuna doğru bakar ve sıfırları iki kutuptur. @ex:ggb-sphere-field örneğindeki $\mathbf{x}$ haritasında yükseklik $z = (1 - u^2 - v^2)/(1 + u^2 + v^2)$'dir ve $\mathbf{w} \cdot \mathbf{x}_u = \mathbf{e}_3 \cdot \mathbf{x}_u = z_u = -4u/(1 + u^2 + v^2)^2$ olur; $v$ için de aynı biçimde. Böylece $\mathbf{c}$, çember üzerinde bir kez dönen $(u, v)$'nin negatif bir katıdır: kuzey kutbunda indeks $1$'dir. Güney kutbunda alan her yönde kutuptan uzağa bakar ve $s$ ile $t$'nin yerlerini değiştirerek haritayı pozitif yapan $\mathbf{y}$ haritasında aynı hesap yine $1$ verir. Toplam $2 = \chi(S^2)$'dir.
:::

::: pitfall pit:ggb-index-sink
İndeks alanın nasıl döndüğünü söyler, içeri mi dışarı mı baktığını değil. $(x, y)$ kaynağı ve $(-x, -y)$ kuyusunun ikisinin de indeksi $1$'dir: çember üzerinde kuyu $r(\cos(t + \pi), \sin(t + \pi))$ olur ve o da saat yönünün tersine bir kez döner. $-1$ indeksi eyere aittir. @ex:ggb-height-gradient örneğinde alan kuzey kutbuna doğru, güney kutbundan dışarı doğru bakar ve iki indeks de $1$'dir.
:::

::: check chk:ggb-poincare-hopf
1. $(y, x)$ ve $(-y, -x)$ düzlem alanlarının $\mathbf{0}$ noktasındaki indeksini bulun.
2. Cinsi $2$ olan bir yüzeydeki bir alanın yalnızca $-1$ indeksli sıfırları var. Kaç tane vardır?
3. @thm:ggb-hairy-ball neden simit için geçerli değildir?
:::
