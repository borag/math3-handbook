---
title: Modelin içindeki bağıntı
source: content/F9-forcing/05-forcing-theorem/04-fnam-star.md
source_hash: "6a3c27b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{\mathbb{1}, a, b\}$ kısmi sıralı kümesini ve $\tau = \{(\emptyset, a), (\emptyset, b)\}$ adını alalım. $\mathbb{1}$ koşulu $\emptyset \in \tau$ önermesini zorlar, çünkü her jenerik filtre $a$'yı veya $b$'yi içerir. Ama $\tau$ içinde $(\emptyset, \mathbb{1})$ elemanı yoktur. $M$'deki bir kişi, $\mathbb{1}$'in bu önermeyi zorladığını “filtre” sözcüğü olmadan nasıl görebilir?

Bu kişi daha güçlü koşullara bakar. $\mathbb{1}$'in altında, işe yarayan bir elemanı olan daha güçlü bir koşul her zaman vardır. $a$ ve $b$ koşulları yoğun bir küme oluşturur. Böylece “her jenerik filtre için” yerine “yoğun bir koşullar kümesi için” deriz.

## Tanım

::: definition def:fnam-star (⊩* bağıntısı)
$\mathbb{P}$ bir zorlama kısmi sıralı kümesi olsun. $p \in \mathbb{P}$ için, $\sigma, \tau, \pi, \bar{\tau}$ $\mathbb{P}$-adları için ve $=$, $\in$, $\neg$, $\wedge$ ve $\forall$ ile kurulan formüller için $p \Vdash^* \varphi(\bar{\tau})$ bağıntısı şu maddelerle tanımlanır.

1. $p \Vdash^* \sigma = \tau$ ancak ve ancak bütün $\pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ ve bütün $q \le p$ için şu geçerliyse sağlanır: $q \Vdash^* \pi \in \sigma$ ancak ve ancak $q \Vdash^* \pi \in \tau$ ise sağlanır.
2. $p \Vdash^* \pi \in \tau$ ancak ve ancak şu özelliği taşıyan $q \le p$ koşullarının kümesi $p$'nin altında yoğunsa sağlanır: $q \le r$ ve $q \Vdash^* \pi = \sigma$ olacak şekilde bir $(\sigma, r) \in \tau$ elemanı vardır.
3. $p \Vdash^* \neg \varphi(\bar{\tau})$ ancak ve ancak $q \Vdash^* \varphi(\bar{\tau})$ olan hiçbir $q \le p$ yoksa sağlanır.
4. $p \Vdash^* \varphi(\bar{\tau}) \wedge \psi(\bar{\tau})$ ancak ve ancak $p \Vdash^* \varphi(\bar{\tau})$ ve $p \Vdash^* \psi(\bar{\tau})$ ise sağlanır.
5. $p \Vdash^* \forall x\, \varphi(x, \bar{\tau})$ ancak ve ancak $p \Vdash^* \varphi(\tau, \bar{\tau})$ her $\mathbb{P}$-adı $\tau$ için geçerliyse sağlanır.

$\mathbb{P} \in M$ için tanımı $M$'nin içinde okuruz. O zaman adlar $M^{\mathbb{P}}$ içindeki adlardır.
:::

$\varphi \vee \psi$ formülünü $\neg(\neg \varphi \wedge \neg \psi)$ olarak, $\varphi \to \psi$ formülünü $\neg(\varphi \wedge \neg \psi)$ olarak ve $\exists x\, \varphi$ formülünü $\neg \forall x\, \neg \varphi$ olarak okuruz. Tanım hiçbir model ve hiçbir filtre kullanmaz. $\mathbf{V}$'deki her kısmi sıralı küme için anlamlıdır.

*Bu bir tanım mıdır?* İlk iki madde birbirini çağırır, bu yüzden bunun sona erdiğini kontrol etmeliyiz. Madde 2'yi madde 1'in içine koyun. $\sigma = \tau$ hakkında karar vermek için, $\pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ olmak üzere $\pi \in \sigma$ ve $\pi \in \tau$ hakkında sorular sorarız. Bunların her biri $\pi = \rho$ sorularını sorar; burada $\rho$, $\operatorname{dom}(\sigma)$ veya $\operatorname{dom}(\tau)$ içindedir. Demek ki $(\sigma, \tau)$ için sorulan soru yalnızca $\operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ içindeki adlardan oluşan $(\pi, \rho)$ ikililerini çağırır. İki düzeyin büyük olanı küçülür:
$$ \max(\operatorname{level}(\pi), \operatorname{level}(\rho)) < \max(\operatorname{level}(\sigma), \operatorname{level}(\tau)) . $$ {#eq:fnam-levels}
Dolayısıyla ad ikilileri arasındaki “tarafından çağrılır” bağıntısı iyi temellidir ve bir ikilinin çağırdığı ikililer bir küme oluşturur. @thm:absm-recursion içindeki iddia 1 gereğince, $(\sigma, \tau)$ ikilisini $\{p : p \Vdash^* \sigma = \tau\}$ kümesine gönderen yalnız bir sınıf fonksiyonu vardır. Sonra madde 2, $\Vdash^*$ bağıntısını $\in$ için tanımlar ve 3 ile 5 arasındaki maddeler formülün kuruluşunu izler. @fig:fnam-star özyinelemeyi gösterir.

::: figure fig:fnam-star {fig=f9-fnam-star width=0.85}
Eşitlik için özyineleme. $(\sigma, \tau)$ ikilisi için sorulan soru, iki tanım kümesindeki $\pi$ adlarının üyeliğini sorar ve bu soruların her biri tanım kümelerindeki iki adın eşitliğini sorar. Düzeyler azalır, bu yüzden özyineleme boş adda sona erer.
:::

$=$ ve $\in$ için özyineleme tek bir tanımdır. 3 ile 5 arasındaki maddeler ise teorinin dışında, formüller üzerinde bir özyinelemedir: her $\varphi$ formülü için başka bir formül, “$p \Vdash^* \varphi(\bar{\tau})$” formülünü elde ederiz. Bunun serbest değişkenleri $p$, $\bar{\tau}$ ve kısmi sıralı kümedir. Madde 5'teki niceleyicisi bütün adlar üzerinde gezinir. Bütün $\varphi$ formülleri için neden tek bir formül olamayacağını Kısım 5.5 söyler.

::: example ex:fnam-star-computation (Üç koşullu bir hesap)
$\mathbb{P} = \{\mathbb{1}, a, b\}$, $\tau = \{(\emptyset, a)\}$ ve $\check{1} = \{(\emptyset, \mathbb{1})\}$ olsun. Hangi koşullar $p \Vdash^* \tau = \check{1}$ bağıntısını sağlar?

*Düzey 0.* $\sigma = \tau = \emptyset$ için madde 1 hiçbir şey sormaz. Bu yüzden her koşul $p \Vdash^* \emptyset = \emptyset$ bağıntısını sağlar.

*Üyelik.* $q$ koşulu $q \Vdash^* \emptyset \in \tau$ bağıntısını ancak ve ancak $\{q' \le q : q' \le a\}$ kümesi $q$'nun altında yoğunsa sağlar. Bu, $q = a$ için doğrudur. $q = b$ için ve $q = \mathbb{1}$ için yanlıştır, çünkü $b$'nin $a$'nın altında bir genişlemesi yoktur. Bütün koşullar $q \Vdash^* \emptyset \in \check{1}$ bağıntısını sağlar.

*Eşitlik.* Tek $\pi$, $\emptyset$'dir. $p = a$ için iki üyelik önermesi bütün $q \le a$ koşullarında uyuşur. $p = b$ ve $p = \mathbb{1}$ için $q = b$ koşulunda uyuşmazlar. Demek ki Kısım 5.1'deki tablonun söylediği gibi, yalnızca $a$ koşulu $p \Vdash^* \tau = \check{1}$ bağıntısını sağlar.
:::

## Kurallar

::: lemma lem:fnam-star-rules (⊩* için kurallar)
$\varphi$ bir formül ve $\bar{\tau}$ $\mathbb{P}$-adları olsun. $\varphi(\bar{\tau})$ yerine $\varphi$ yazarız.

1. $p \Vdash^* \varphi$ ve $q \le p$ ise $q \Vdash^* \varphi$ olur.
2. $\{q \le p : q \Vdash^* \varphi\}$ kümesi $p$'nin altında yoğunsa $p \Vdash^* \varphi$ olur.
3. Ya $p \Vdash^* \varphi$ olur ya da en az bir $q \le p$ koşulu $q \Vdash^* \neg \varphi$ bağıntısını sağlar.
4. Hiçbir $p$, $p \Vdash^* \varphi$ ve $p \Vdash^* \neg \varphi$ bağıntılarının ikisini birden sağlamaz.
:::

Demek ki daha güçlü bir koşul tersini söylemedikçe bir koşul $p \Vdash^* \varphi$ bağıntısını sağlar.

::: proof
İddia 1 ve 2'yi formül üzerinde tümevarımla, önce $\in$ için ispatlarız.

*Üyelik.* $q \le p$ için $E_q$, madde 2'deki kümenin $q$ koşulu için olanı olsun. O zaman $E_q = \{s \in E_p : s \le q\}$ olur. $E_p$ kümesi $p$'nin altında yoğunsa $E_q$ kümesi $q$'nun altında yoğundur. Bu, iddia 1'dir. İddia 2 için $s \le p$ olsun. $q \Vdash^* \pi \in \tau$ olan bir $q \le s$ vardır, dolayısıyla $E_q \subseteq E_p$ içinde bir $t \le q$ vardır. Buna göre $E_p$ kümesi $p$'nin altında yoğundur.

*Eşitlik.* İddia 1 açıktır, çünkü madde 1 bütün $q \le p$ koşullarından söz eder. İddia 2 için $D = \{s \le p : s \Vdash^* \sigma = \tau\}$ kümesi $p$'nin altında yoğun olsun. $\pi \in \operatorname{dom}(\sigma) \cup \operatorname{dom}(\tau)$ olsun ve $q \le p$ koşulu $q \Vdash^* \pi \in \sigma$ bağıntısını sağlasın. $q \Vdash^* \pi \in \tau$ olduğunu göstermeliyiz. Her $s \le q$ için $t \in D$ olan bir $t \le s$ vardır. $\in$ için iddia 1 gereğince $t \Vdash^* \pi \in \sigma$ olur ve $t \in D$ olması $t \Vdash^* \pi \in \tau$ verir. Demek ki bu $t$ koşullarının kümesi $q$'nun altında yoğundur ve $\in$ için iddia 2, $q \Vdash^* \pi \in \tau$ verir. Öbür yön aynıdır.

*Değilleme.* İddia 1, madde 3'ten açıktır. İddia 2 için $D = \{q \le p : q \Vdash^* \neg \varphi\}$ kümesi $p$'nin altında yoğun olsun. Bir $q \le p$ koşulunun $q \Vdash^* \varphi$ bağıntısını sağladığını varsayalım. $D$ içinde bir $r \le q$ alalım. O zaman $\varphi$ için iddia 1 gereğince $r \Vdash^* \varphi$ olur, bu da $r \Vdash^* \neg \varphi$ ile çelişir.

*Tümel evetleme ve $\forall$.* Her iki iddia da formülün parçalarından formüle geçer. $\{q \le p : q \Vdash^* \forall x\, \varphi(x)\}$ kümesi $p$'nin altında yoğunsa, her $\tau$ adı için daha büyük olan $\{q \le p : q \Vdash^* \varphi(\tau)\}$ kümesi $p$'nin altında yoğundur. Demek ki $p \Vdash^* \varphi(\tau)$ her $\tau$ için geçerlidir.

*İddia 3 ve 4.* $p \Vdash^* \varphi$ bağıntısının yanlış olduğunu varsayalım. İddia 2 gereğince öyle bir $q \le p$ vardır ki hiçbir $r \le q$ koşulu $r \Vdash^* \varphi$ bağıntısını sağlamaz. Bu, $q \Vdash^* \neg \varphi$ demektir. İddia 4, $q = p$ alınan madde 3'tür.
:::

::: lemma lem:fnam-star-derived (Öbür mantık işaretleri)
Aynı harflerle şunlar geçerlidir:

1. $p \Vdash^* \varphi \vee \psi$ ancak ve ancak $\{q \le p : q \Vdash^* \varphi \text{ veya } q \Vdash^* \psi\}$ kümesi $p$'nin altında yoğunsa sağlanır;
2. $p \Vdash^* \varphi \to \psi$ ancak ve ancak $q \Vdash^* \varphi$ olan her $q \le p$ koşulu $q \Vdash^* \psi$ bağıntısını sağlıyorsa sağlanır;
3. $p \Vdash^* \exists x\, \varphi(x)$ ancak ve ancak $\{q \le p : q \Vdash^* \varphi(\tau) \text{ en az bir ad için: } \tau\}$ kümesi $p$'nin altında yoğunsa sağlanır.
:::

::: proof
*İddia 1.* Sol taraf, hiçbir $q \le p$ koşulunun $q \Vdash^* \neg \varphi$ ve $q \Vdash^* \neg \psi$ bağıntılarının ikisini birden sağlamadığını söyler. Bunu varsayalım ve $q \le p$ olsun. İkisinden biri $q$ koşulunda sağlanmaz, diyelim ki birincisi. O zaman bir $r \le q$ koşulu $r \Vdash^* \varphi$ bağıntısını sağlar. Demek ki küme $p$'nin altında yoğundur. Karşıtı için küme $p$'nin altında yoğun olsun ve bir $q \le p$ koşulu ikisini birden sağlasın. Bir $r \le q$ koşulu kümenin içindedir, bu da @lem:fnam-star-rules içindeki iddia 4 ile çelişir.

*İddia 2.* Sol taraf, hiçbir $q \le p$ koşulunun $q \Vdash^* \varphi$ ve $q \Vdash^* \neg \psi$ bağıntılarının ikisini birden sağlamadığını söyler. Bunu varsayalım ve $q \le p$ koşulu $q \Vdash^* \varphi$ bağıntısını sağlasın. Hiçbir $r \le q$ koşulu $r \Vdash^* \neg \psi$ bağıntısını sağlamaz, bu yüzden @lem:fnam-star-rules içindeki iddia 3 gereğince $q \Vdash^* \psi$ olur. Karşıtı iddia 4'ten çıkar.

*İddia 3.* İspat, iddia 1'in ispatıdır; yalnızca iki önermenin yerinde her $\tau$ adı için bir $\varphi(\tau)$ önermesi vardır.
:::

::: remark rem:fnam-kripke (Sezgici mantıkta aynı sözcük)
Kripke'nin sezgici mantık modelleri [@kripke1965] de “zorlar” sözcüğünü kullanır. Orada $p$ bir bilgi aşamasıdır ve $q \le p$ daha sonraki bir aşamadır. Değilleme maddesi aynıdır: daha sonraki hiçbir aşama $\varphi$'yi zorlamıyorsa $p$, $\neg \varphi$ formülünü zorlar. Ama orada bir aşama, ikisinden birini zorlamadıkça $\varphi \vee \psi$ formülünü zorlamaz, bir tanığı olmadıkça da $\exists x\, \varphi$ formülünü zorlamaz. Bu yüzden $\varphi \vee \neg \varphi$ sağlanmayabilir. Burada ise “$p$'nin altında yoğun” olmak yeterlidir ve bu, mantığı klasik yapar: @lem:fnam-star-rules içindeki iddia 3 gereğince her koşul $p \Vdash^* \varphi \vee \neg \varphi$ bağıntısını sağlar.
:::

::: check chk:fnam-star
1. $\mathbb{P} = \{\mathbb{1}, a, b\}$ olsun. Maddeleri kullanarak $p \Vdash^* \{(\emptyset, a)\} = \{(\emptyset, b)\}$ olan bütün $p$ koşullarını ve $p \Vdash^* \neg\, (\{(\emptyset, a)\} = \{(\emptyset, b)\})$ olan bütün $p$ koşullarını bulun.
2. Her ad için $p \Vdash^* \sigma = \sigma$ olduğunu gösterin. Şu sonucu çıkarın: $(\sigma, r) \in \tau$ ve $p \le r$ ise $p \Vdash^* \sigma \in \tau$ olur.
3. $p \Vdash^* \neg \neg \varphi$ bağıntısının ancak ve ancak $p \Vdash^* \varphi$ ise sağlandığını gösterin.
:::
