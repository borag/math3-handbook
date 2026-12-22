---
title: "Fermat'nın son teoreminin birinci durumu"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/06-cyfd-first-case.md
source_hash: "30789cfe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık 1847 ispatının doğru biçimi için gereken her şeye sahibiz. Teoremi ifade ediyor, idealler üzerine bir lemma ispatlıyor, sonra $p$ modülündeki hesabı yapıyoruz.

## İfade

Tek sayı olan bir $p$ asalı için Fermat'nın son teoremi iki parçaya ayrılır. $x^p + y^p = z^p$ denkleminin, $p \nmid xyz$ olan hiçbir tam sayı çözümü olmadığını söyleyen parçaya **Fermat'nın son teoreminin birinci durumu** (first case of Fermat's last theorem) denir. İkinci durum, $p$'nin $xyz$'yi böldüğü ve $xyz \neq 0$ olan çözümler hakkındadır.

Küçük $p$ için bir denklik denenebilir. Bir küp $9$ modülünde $0$ ya da $\pm1$'dir. $3 \nmid xyz$ ise $x^3 + y^3$, $9$ modülünde $0$ ya da $\pm2$'dir, $z^3$ ise $\pm1$'dir. Demek ki birinci durum $p = 3$ için doğrudur. Aynı biçimde bir beşinci kuvvet $25$ modülünde $0$, $\pm1$ ya da $\pm7$'dir. $5 \nmid xyz$ ise $x^5 + y^5$; $0$, $\pm2$, $\pm6$, $\pm8$ ya da $\pm14$'tür ve bunların hiçbiri $25$ modülünde $\pm1$ ya da $\pm7$ değildir. Ama $p = 7$ için $49$ modülündeki denkliğin çözümleri vardır (@exr:cyfd-forty-nine). Demek ki daha iyi bir fikre ihtiyacımız vardır.

::: theorem thm:cyfd-first-case (Kummer: düzenli bir asal için birinci durum)
$p$ düzenli bir asal olsun. O zaman $x^p + y^p = z^p$ ve $p \nmid xyz$ olan hiçbir $x, y, z$ tam sayısı yoktur.
:::

## İdealler aralarında asaldır

::: lemma lem:cyfd-coprime (Aralarında asal çarpanlar)
$x$ ve $y$, $p \nmid x + y$ olan, aralarında asal tam sayılar olsun. O zaman $0 \leq i < p$ için $(x + \zeta^i y)$ idealleri $\mathbb{Z}[\zeta]$'da ikişer ikişer aralarında asaldır.
:::

::: proof
$0 \leq i < j < p$ olmak üzere bir $\mathfrak{q}$ asalının $x + \zeta^i y$ ve $x + \zeta^j y$'yi içerdiğini varsayın. O zaman $\zeta^i(1 - \zeta^{j-i})y$ farkını içerir. $1 - \zeta^{j-i}$ sayısı @eq:cyfd-ratio gereğince bir birim ile $\lambda$'nın çarpımıdır. Demek ki $\lambda y \in \mathfrak{q}$ olur. Aynı biçimde $\zeta^j(x + \zeta^i y) - \zeta^i(x + \zeta^j y)$, $\lambda x \in \mathfrak{q}$ verir.

$\lambda \notin \mathfrak{q}$ ise $x, y \in \mathfrak{q}$ ve, $x$ ile $y$ aralarında asal olduğundan, $1 \in \mathfrak{q}$ olur. Bu yanlıştır. $\lambda \in \mathfrak{q}$ ise $\zeta^i \equiv 1 \pmod{\mathfrak{q}}$ olur, dolayısıyla $x + y \in \mathfrak{q}$ olur. Ayrıca $\lambda$, $p$'yi böldüğünden $\mathfrak{q} \cap \mathbb{Z} = p\mathbb{Z}$'dir. Demek ki varsayıma aykırı olarak $p \mid x + y$ olur.
:::

## İspat

::: proof (@thm:cyfd-first-case teoreminin ispatı)
$p = 3$ için $9$ modülündeki denklik vardır. $p \geq 5$ olsun ve bir çözüm olduğunu varsayın.

*Adım 1. Simetrik bir denklem.* $z$ yerine $-z$ koyun. O zaman $p \nmid xyz$ ile $x^p + y^p + z^p = 0$ olur ve $x$, $y$ ve $z$ aynı rolü oynar. Bir asal bu sayılardan ikisini bölüyorsa üçüncüyü de böler ve üçünü de ona böleriz. Demek ki ikişer ikişer aralarında asal olduklarını varsayabiliriz. Fermat'nın küçük teoremi gereğince $x + y + z \equiv 0 \pmod p$ olur. $x \equiv y \equiv z \pmod p$ ise $3x \equiv 0$ olur; bu yanlıştır, çünkü $p \geq 5$ ve $p \nmid x$'tir. Demek ki sayılardan ikisi $p$ modülünde farklıdır ve bunlara $x$ ve $y$ diyoruz. Şimdi şu geçerlidir:
$$ x \not\equiv y \pmod p , \qquad p \nmid x + y , $$ {#eq:cyfd-choice}
çünkü $x + y \equiv -z$'dir.

*Adım 2. İdealler.* @eq:cyfd-factor gereğince şu geçerlidir:
$$ \prod_{i=0}^{p-1}(x + \zeta^i y) = (-z)^p . $$
Çarpanlar @lem:cyfd-coprime gereğince ikişer ikişer aralarında asaldır. Demek ki her $(x + \zeta^i y)$ ideali bir $p$-inci kuvvettir (@prop:idfn-product-power). Özel olarak $(x + \zeta y) = \mathfrak{a}^p$ olur.

*Adım 3. Sayılara dönüş.* $\mathfrak{a}^p$ ideali esastır ve $p$ düzenlidir. @lem:cyfd-regular gereğince $\alpha \in \mathbb{Z}[\zeta]$ ile $\mathfrak{a} = (\alpha)$ olur. Demek ki bir $u$ birimiyle $x + \zeta y = u\alpha^p$ olur.

*Adım 4. Birim ortadan kalkar.* @cor:cyfd-units-integer gereğince şu koşulu sağlayan bir $k$ tam sayısı vardır:
$$ x + \zeta y - \zeta^k x - \zeta^{k-1}y \equiv 0 \pmod p . $$ {#eq:cyfd-four-terms}

*Adım 5. Çelişki.* $0 \leq k < p$ alabiliriz. $0$, $1$, $k$, $k - 1$ dört üssünü $p$ modülünde karşılaştırıyoruz.

- $k = 0$ ise $x$'li terimler birbirini götürür ve $(\zeta - \zeta^{-1})y$, $p$'ye bölünür. $1$ ve $-1$ üsleri $p$ modülünde farklıdır. @lem:cyfd-basis gereğince $p \mid y$ olur.
- $k = 1$ ise denklik $(x - y)(1 - \zeta) \equiv 0$'dır. @lem:cyfd-basis gereğince, @eq:cyfd-choice seçimine aykırı olarak, $p \mid x - y$ olur.
- $k = 2$ ise $y$'li terimler birbirini götürür ve $x(1 - \zeta^2) \equiv 0$ olur. Demek ki $p \mid x$ olur.
- $3 \leq k \leq p - 1$ ise $0$, $1$, $k - 1$ ve $k$ dört farklı üstür. $\zeta$'nın $p \geq 5$ tane kuvveti vardır, dolayısıyla bir kuvvetin katsayısı $0$'dır ve @lem:cyfd-basis uygulanır. Demek ki $p \mid x$ olur.

Her durum $p \nmid xyz$ ile ya da $x \not\equiv y$ ile çelişir.
:::

@fig:cyfd-proof adımları ve her varsayımın yerini gösterir.

::: figure fig:cyfd-proof {fig=t2-cyfd-proof width=0.95}
Birinci durumun ispatının adımları. Bir okun üzerindeki etiket, adımın kullandığı olgudur. $p$'nin düzenli olduğu varsayımı yalnızca bir kez, ideal ile sayı arasında kullanılır.
:::

::: example ex:cyfd-first-case-five ($p = 5$ için ispat)
$p = 5$ için Adım 5, var olan bütün yeri kullanır. $k = 3$ durumunun üsleri $0, 1, 2, 3$, $k = 4$ durumunun üsleri $0, 1, 3, 4$'tür. Her iki durumda $\zeta$'nın tek bir kuvveti eksiktir. $p = 3$ için dört üsse yer yoktur ve $1 + \zeta + \zeta^2 = 0$ toplamı akıl yürütmeyi bozar. Onun yerini $9$ modülündeki denklik alır.
:::

::: pitfall pit:cyfd-choice ($x \equiv y$ durumu)
$k = 1$ durumu yalnızca $x \equiv y \pmod p$ verir. Bu, kendi başına bir çelişki değildir. Üç sayının adları, Adım 1'deki gibi, çarpanlara ayırmadan önce seçilmelidir. $x^p + y^p = z^p$ ile başlanır ve $z$'nin işareti değiştirilmezse üç sayının simetrisi gizli kalır ve bu durum gözden kaçabilir.
:::

## İspat neyi kapsar

$100$'den küçük düzenli asallar, Kısım 8'in gösterdiği gibi, $37$, $59$ ve $67$ dışındaki, tek sayı olan bütün asallardır. Demek ki teorem birinci durumu $100$'den küçük $21$ üs için çözer. Düzensiz bir asal için ispat Adım 3'te ve yalnızca orada durur. $\mathfrak{a}$'nın sınıfı hakkında daha zayıf bilgi yine de kullanılabilir. Bu sınıf keyfî değildir, çünkü özel bir denklemden gelir ve sonraki teorinin büyük bir kısmı böyle sınıfları inceler.

::: check chk:cyfd-first-case
1. $p$ modülündeki bir denklik, neden hiçbir $p$ için birinci durumu ispatlamaya yetmez?
2. İspat $p \nmid xyz$ koşulunu hangi adımlarda kullanır?
3. $p = 5$, $x = 1$, $y = 1$ olsun. $x + \zeta^i y$ sayılarının ortak çarpanı nedir? Aynısını $x = 2$, $y = 3$ için yapın.
:::
