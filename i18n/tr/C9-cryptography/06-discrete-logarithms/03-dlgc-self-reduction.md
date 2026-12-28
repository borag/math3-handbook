---
title: En kötü durum ortalama durumdur
source: content/C9-cryptography/06-discrete-logarithms/03-dlgc-self-reduction.md
source_hash: "97b1082d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@def:dlgc-ddh içindeki avantaj, düzgün dağılımlı $a$, $b$ ve $c$ üsleri üzerinden bir ortalamadır. Avantajı $0.01$ olan bir ayırt edici, üçlülerin çoğunda başarısız olup birkaçında haklı çıkabilir. Ama değişimi kullanan biri bir ortalamayla karşılaşmaz: kendi oturumunun ürettiği tek üçlüyle karşılaşır. Karar problemi çoğu üçlü için kolay, onunki için zor olabilir mi, ya da tersi olabilir mi? Bu kısım olamayacağını gösterir. Asal mertebeli bir grupta her üçlü, düzgün dağılımlı bir üçlüye dönüştürülebilir, bu yüzden ortalamada çalışan bir ayırt edici her girdide çalışır.

Ayrık logaritma, düşünceyi en yalın biçimiyle gösterir. $\mathcal{A}$, düzgün dağılımlı bir elemanın logaritmasını $\varepsilon$ olasılıkla bulsun. Herhangi bir $h \in \mathbb{G}$ verildiğinde, düzgün dağılımlı bir $u \in \mathbb{Z}/q\mathbb{Z}$ çekin ve $\mathcal{A}$'yı $h g^u$ üzerinde çalıştırın. $h$ ne olursa olsun bu eleman düzgün dağılır, çünkü $u \mapsto h g^u$, $\mathbb{Z}/q\mathbb{Z}$'den $\mathbb{G}$ üzerine birebir örten bir dönüşümdür. $\mathcal{A}$, $g^{x'} = h g^u$ olan bir $x'$ döndürürse $x' - u$, $h$'nin logaritmasıdır. Demek ki yeni algoritma her $h$ için $\varepsilon$ olasılıkla başarılı olur. Cevabını bir kuvvetle kontrol eder; bu yüzden $k$ bağımsız çalıştırmanın hepsinin $h$ üzerinde başarısız olması olasılığı en çok $(1 - \varepsilon)^k$'dir. Bir problemin her örneğini düzgün dağılımlı bir örneğe gönderen bir dönüşüme, cevaptan geri dönüş yoluyla birlikte, o problemin bir **rastgele öz indirgeme**si (random self-reduction) denir.

Karar problemi için dönüşüm bir şeyi daha korumalıdır: Diffie-Hellman üçlülerini Diffie-Hellman üçlülerine, diğer üçlüleri diğer üçlülere göndermelidir. $X = g^x$, $Y = g^y$ ve $Z = g^z$ yazarız ve $d = z - xy \in \mathbb{Z}/q\mathbb{Z}$ elemanına üçlünün sapması deriz. Bir üçlü, ancak ve ancak sapması 0 ise bir Diffie-Hellman üçlüsüdür.

::: lemma lem:dlgc-randomize (Bir üçlüyü rastgeleleştirme)
$\mathbb{G}$, üreteci $g$ olan, asal $q$ mertebeli devirli bir grup olsun ve $(X, Y, Z) \in \mathbb{G}^3$ olsun. $u$, $v$ ve $w$'yi $\mathbb{Z}/q\mathbb{Z}$ üzerinde bağımsız ve düzgün dağılımlı çekin ve şunları koyun:
$$ X' = X^w g^u , \qquad Y' = Y g^v , \qquad Z' = Z^w\, Y^u\, X^{wv}\, g^{uv} . $$ {#eq:dlgc-randomize}
$(X, Y, Z)$ bir Diffie-Hellman üçlüsü ise $(X', Y', Z')$ düzgün dağılımlı bir Diffie-Hellman üçlüsüdür. Değilse $(X', Y', Z')$, $\mathbb{G}^3$ üzerinde düzgün dağılır. Dönüşüm $O(\log q)$ grup işlemi kullanır.
:::

İspatın özü üslerde yapılan bir hesaptır. $X' = g^{x'}$, $Y' = g^{y'}$ ve $Z' = g^{z'}$ ile $x' = wx + u$, $y' = y + v$ ve $z' = wz + uy + wvx + uv$ elde ederiz. O zaman
$$ z' - x'y' = wz + uy + wvx + uv - (wx + u)(y + v) = w(z - xy) . $$ {#eq:dlgc-defect}
Demek ki dönüşüm, sapmayı $w$ ile çarpar ve ilk iki üssü $u$ ve $v$ ile kaydırır. $d = 0$ olduğunda yeni sapma 0'dır ve $(x', y')$ düzgün dağılır. $d \ne 0$ olduğunda $(x', y', wd)$ üçlüsü $(\mathbb{Z}/q\mathbb{Z})^3$ üzerinde düzgün dağılır, çünkü $q$ asal olduğunda $w \mapsto wd$, $\mathbb{Z}/q\mathbb{Z}$'nin birebir örten bir dönüşümüdür. Tam ispat @exr:dlgc-randomize alıştırmasıdır. @fig:dlgc-randomize, mertebesi 5 olan bir grupta iki durumu da gösterir; orada program $(u, v, w)$ için 125 seçimin hepsini sayar.

::: figure fig:dlgc-randomize {fig=c9-dlgc-randomize width=0.95}
$11$ modülünde $4$'ün ürettiği 5 mertebeli grupta, $(u, v, w)$ için 125 seçimin hepsi üzerinden iki üçlünün @eq:dlgc-randomize altındaki görüntüleri. Her hücre bir $(x', y')$ üs ikilisidir ve içindeki beş kutu $z'$'nün $0, 1, \ldots, 4$ değerleridir. (a) $(g, g^2, g^2)$ Diffie-Hellman üçlüsü, 25 Diffie-Hellman üçlüsünün her birine, yani her hücrenin $z' = x'y'$ kutusuna 5 kez gider. (b) Sapması 2 olan $(g, g^2, g^4)$ üçlüsü, 125 üçlünün her birine bir kez gider.
:::

Lemma asal bir mertebe gerektirir. $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde sapma $\mathbb{Z}/(p-1)\mathbb{Z}$'nin bir elemanıdır ve $d$ ile $p - 1$'in ortak bir çarpanı olduğunda, örneğin $d$ çift sayı olduğunda, $w \mapsto wd$ orada birebir örten değildir. @prop:dlgc-ddh-fails önermesinin kullandığı boşluk budur.

Şimdi lemmayı kullanalım. $\mathcal{D}$, bir $(\mathbb{G}, q, g)$ grubu için bir ayırt edici olsun ve düzgün dağılımlı $a$, $b$ ve $c$ ile şunu yazalım:
$$ p_{\mathrm{real}} = \Pr[\mathcal{D}(g^a, g^b, g^{ab}) = 1], \qquad p_{\mathrm{rand}} = \Pr[\mathcal{D}(g^a, g^b, g^c) = 1] $$
Avantajı $\lvert p_{\mathrm{real}} - p_{\mathrm{rand}} \rvert$'dir.

::: theorem thm:dlgc-self-reduction (Ortalamada çalışan bir ayırt edici her üçlüye karar verir)
$\mathcal{D}$, asal $q$ mertebeli devirli bir $\mathbb{G}$ grubu için süresi $t$ ve avantajı en az $\varepsilon > 0$ olan bir ayırt edici olsun ve $0 < \delta < 1$ olsun. $n = \lceil 8 \ln(6/\delta) / \varepsilon^2 \rceil$ koyun. $\mathcal{D}$'yi $3n$ kez çağıran ve ayrıca $O(n \log q)$ grup işlemi yapan bir $\mathcal{D}^*$ algoritması vardır. Bu algoritma her $(X, Y, Z) \in \mathbb{G}^3$ üçlüsünde, en az $1 - \delta$ olasılıkla, üçlü bir Diffie-Hellman üçlüsü ise 1, değilse 0 döndürür.
:::

İspatın planı üç adımdan oluşur.

1. $\mathcal{D}^*$, $p_{\mathrm{real}}$ ve $p_{\mathrm{rand}}$ değerlerini kendi yaptığı üçlüler üzerinde ölçer.
2. Girdiyi @lem:dlgc-randomize ile $n$ kez rastgeleleştirir ve $\mathcal{D}$'nin ne sıklıkla 1 dediğini ölçer. Lemma gereğince bu oran, girdiye bağlı olarak $p_{\mathrm{real}}$ ya da $p_{\mathrm{rand}}$ değerini kestirir.
3. İki kestirimden daha yakın olanına göre cevap verir. Hatayı Hoeffding eşitsizliği sınırlar.

::: proof
Adım 1. $\mathcal{D}^*$, yeni ve düzgün dağılımlı $a, b$ ile $n$ tane $(g^a, g^b, g^{ab})$ üçlüsü çeker ve $\mathcal{D}$'yi her birinde yeni rastgele seçimlerle çalıştırır. $\hat p_{\mathrm{real}}$, 1 döndüren çalıştırmaların oranı olsun. Aynı şekilde $\mathcal{D}$'yi $n$ tane $(g^a, g^b, g^c)$ üçlüsünde çalıştırır ve $\hat p_{\mathrm{rand}}$ oranını elde eder.

Adım 2. $\mathcal{D}^*$, @eq:dlgc-randomize dönüşümünü $(u, v, w)$ için $n$ bağımsız seçimle $(X, Y, Z)$ üçlüsüne uygular, $\mathcal{D}$'yi her görüntüde çalıştırır ve $\hat f$ ile 1 döndüren çalıştırmaların oranını gösterir. Girdiyi sabit tutalım. Girdi bir Diffie-Hellman üçlüsü ise @lem:dlgc-randomize gereğince her görüntü düzgün dağılımlı bir Diffie-Hellman üçlüsüdür ve dağılımı, düzgün dağılımlı $a$ ve $b$ ile $(g^a, g^b, g^{ab})$'nin dağılımıdır. Bu yüzden her çalıştırma $p_{\mathrm{real}}$ olasılıkla 1 döndürür. Girdi bir Diffie-Hellman üçlüsü değilse her görüntü $\mathbb{G}^3$ üzerinde düzgün dağılır; bu, $(g^a, g^b, g^c)$'nin dağılımıdır ve her çalıştırma $p_{\mathrm{rand}}$ olasılıkla 1 döndürür. İki durumda da $n$ çalıştırma bağımsızdır, çünkü yeni $(u, v, w)$ ve $\mathcal{D}$'nin yeni rastgele seçimlerini kullanırlar. $f$, birinci durumda $p_{\mathrm{real}}$, ikinci durumda $p_{\mathrm{rand}}$ olsun.

Adım 3. $\mathcal{D}^*$, $\lvert \hat f - \hat p_{\mathrm{real}} \rvert < \lvert \hat f - \hat p_{\mathrm{rand}} \rvert$ ise 1, aksi hâlde 0 döndürür. $\hat p_{\mathrm{real}}$, $\hat p_{\mathrm{rand}}$ ve $\hat f$ değerlerinin her biri, değerleri $\{0, 1\}$ içinde olan $n$ bağımsız değişkenin ortalamasıdır; beklenen değerleri $p_{\mathrm{real}}$, $p_{\mathrm{rand}}$ ve $f$'dir. Hoeffding eşitsizliği (@thm:hoeffding) gereğince her birinin beklenen değerinden uzaklığının $\varepsilon/4$ ya da daha fazla olması olasılığı en çok $2 e^{-2n(\varepsilon/4)^2} = 2 e^{-n\varepsilon^2/8}$'dir. Birleşim sınırı ve $n$'nin seçimi gereğince, en az $1 - 6 e^{-n\varepsilon^2/8} \ge 1 - \delta$ olasılıkla üçünün de beklenen değerine uzaklığı $\varepsilon/4$'ten küçüktür.

Bunun gerçekleştiğini ve girdinin bir Diffie-Hellman üçlüsü olduğunu, yani $f = p_{\mathrm{real}}$ olduğunu varsayalım. O zaman $\lvert \hat f - \hat p_{\mathrm{real}} \rvert \le \lvert \hat f - f \rvert + \lvert p_{\mathrm{real}} - \hat p_{\mathrm{real}} \rvert < \varepsilon/2$ olur. Ayrıca
$$ \lvert \hat f - \hat p_{\mathrm{rand}} \rvert \ge \lvert p_{\mathrm{real}} - p_{\mathrm{rand}} \rvert - \lvert \hat f - p_{\mathrm{real}} \rvert - \lvert p_{\mathrm{rand}} - \hat p_{\mathrm{rand}} \rvert > \varepsilon - \tfrac{\varepsilon}{4} - \tfrac{\varepsilon}{4} = \tfrac{\varepsilon}{2} . $$
Demek ki $\mathcal{D}^*$ 1 döndürür. Girdi bir Diffie-Hellman üçlüsü değilse, iki kestirimin rolleri yer değiştirerek aynı argüman $\mathcal{D}^*$'ın 0 döndürdüğünü gösterir.

Her rastgeleleştirme ve her örnek üçlü, ardışık kare almayla $O(\log q)$ grup işlemine mal olur ve bunlardan $3n$ tane vardır. $\mathcal{D}$, $3n$ kez çağrılır.
:::

$\mathcal{D}^*$ algoritması, $n$'yi seçmek için $\varepsilon$'u ya da onun bir alt sınırını bilmelidir. $p_{\mathrm{real}}$ değerinin $p_{\mathrm{rand}}$ değerinden büyük olup olmadığını bilmesi gerekmez: bunu ona iki kestirim söyler. Bir grup üretme algoritması için avantaj, aynı zamanda $\mathrm{Gen}$'in döndürdüğü gruplar üzerinden bir ortalamadır ve teorem, $\mathcal{D}$'nin avantajının $\varepsilon$ olduğu her gruba uygulanır. $\varepsilon \ge 1/\mathrm{poly}(\lambda)$ olduğunda $3n = O(\log(1/\delta)/\varepsilon^2)$ maliyeti polinomdur. Örneğin $\varepsilon = 0.01$ ve $\delta = 2^{-40}$ için $n = \lceil 8 \ln(6 \cdot 2^{40}) / 10^{-4} \rceil = 2\,361\,412$ olur, yani $\mathcal{D}^*$ yaklaşık $7.1$ milyon çağrı yapar.

Demek ki asal mertebeli bir grupta kolay üçlüler ve zor üçlüler yoktur. Ya karar problemi ortalamada zordur, ki varsayım bunu söyler, ya da her girdide çözülebilir. Aynısı hesaplamalı problem için de geçerlidir: $X' = X g^u$ ve $Y' = Y g^v$ ile $g^{(x+u)(y+v)}$ cevabı, $X^v Y^u g^{uv}$'ye bölününce $g^{xy}$'yi verir.

::: check chk:dlgc-self-reduction
Örnek grupta $(X, Y, Z) = (572, 1777, 348)$ ve $u = v = 0$, $w = 2$ alın. $(X', Y', Z')$'nün üslerini $a = 123$ ve $b = 456$ cinsinden hesaplayın ve görüntünün bir Diffie-Hellman üçlüsü olup olmadığını söyleyin.
:::
