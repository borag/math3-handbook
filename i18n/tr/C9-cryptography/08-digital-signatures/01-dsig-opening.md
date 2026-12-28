---
title: Bir imza neyi ispatlar
source: content/C9-cryptography/08-digital-signatures/01-dsig-opening.md
source_hash: "648a009d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mesaj doğrulama kodu, alıcının bir metnin ortak anahtarı taşıyan birinden geldiğini kontrol etmesini sağlar. Bir yabancının ortak anahtarı yoktur. Diffie ve Hellman 1976'da iki anahtarlı bir şema önerdiler: imzalayan birini saklar, diğerini herkes okur. Açık anahtarı olan herkes bir imzayı doğrulayabilir ve gizli anahtarı olmayan hiç kimse yeni bir imza üretemez. Bu kısım son cümleyi kesinleştirir.

::: definition def:dsig-scheme (İmza şeması)
$\mathcal{M}$ bir mesaj kümesi olsun; örneğin $\{0,1\}^*$ ya da $\{0,1\}^{\ell(\lambda)}$. $\mathcal{M}$ için bir **dijital imza** (digital signature) şeması, verimli algoritmalardan oluşan bir $(\mathrm{Gen}, \mathrm{Sign}, \mathrm{Vrfy})$ üçlüsüdür.

1. $\mathrm{Gen}$, $1^\lambda$ alır ve bir $(pk, sk)$ anahtar çifti, yani açık anahtarı ve gizli anahtarı döndürür. Rastgele seçimler kullanabilir.
2. $\mathrm{Sign}$, $sk$ ile bir $m \in \mathcal{M}$ mesajı alır ve bir $\sigma$ imzası döndürür. $\sigma \leftarrow \mathrm{Sign}_{sk}(m)$ yazarız. Rastgele seçimler kullanabilir.
3. $\mathrm{Vrfy}$, $pk$ ile bir $m$ mesajı ve bir $\sigma$ imzası alır ve 1 (geçerli) ya da 0 (geçersiz) döndürür. Hiçbir rastgele seçim kullanmaz. $\mathrm{Vrfy}_{pk}(m, \sigma)$ yazarız.

$\mathrm{Gen}$ algoritmasının döndürebileceği her $(pk, sk)$ çifti ve her $m \in \mathcal{M}$ için $\mathrm{Vrfy}_{pk}(m, \mathrm{Sign}_{sk}(m)) = 1$ ise şema doğrudur.
:::

Bir imza neye direnmelidir? Saldırgan açık anahtarı bilir. Kendi seçtiği mesajların imzalarını da görebilir: bir sunucu istemcilerinin gönderdiğini imzalar, bir noter insanların getirdiği kâğıtları imzalar. Saldırgan, imzalayanın imzalamadığı herhangi bir mesaj için geçerli herhangi bir imza üretirse kazanır. Mesajın anlamlı olması gerekmez, çünkü bugün anlamı olmayan bir metin yarın bir anlam kazanabilir. Bu tanımı 1988'de Goldwasser, Micali ve Rivest verdi [@goldwassermicalirivest1988].

::: definition def:dsig-unforgeable (İmzaların taklit edilemezliği)
$\Pi = (\mathrm{Gen}, \mathrm{Sign}, \mathrm{Vrfy})$ bir imza şeması ve $\mathcal{A}$ bir saldırgan olsun. $\mathsf{Forge}_{\mathcal{A}, \Pi}(\lambda)$ oyunu şöyle ilerler.

1. Meydan okuyan $(pk, sk) \leftarrow \mathrm{Gen}(1^\lambda)$ çeker ve $1^\lambda$ ile $pk$'yi $\mathcal{A}$'ya verir.
2. $\mathcal{A}$, kendi seçtiği $m$ mesajları için bir imzalama kâhinine $\mathrm{Sign}_{sk}(m)$ sorabilir; her birini önceki cevapları gördükten sonra seçer. $Q$, sorduğu mesajların kümesi olsun.
3. $\mathcal{A}$ bir $(m^*, \sigma^*)$ ikilisi döndürür.

$\mathrm{Vrfy}_{pk}(m^*, \sigma^*) = 1$ ve $m^* \notin Q$ ise $\mathcal{A}$ kazanır. Avantajı $\mathrm{Adv}_{\Pi}(\mathcal{A}) = \Pr[\mathcal{A} \text{ kazanır}]$ olasılığıdır. Her verimli saldırganın avantajı ihmal edilebilirse şema seçilmiş mesajlar altında taklit edilemezdir.
:::

Oyunda gizli bir bit yoktur; bu yüzden avantaj, kazanma olasılığının $1/2$'ye uzaklığı değil, kendisidir. Tanımın güçlü biçiminde saldırgan, $(m^*, \sigma^*)$ ikilisi cevaplardan biri olmadıkça, eski bir mesaj için yeni bir $\sigma^*$ imzasıyla da kazanır. Bölüm 4 aynı iki tanımı mesaj doğrulama kodları için yapar (@def:hmsg-unforgeable).

## İmza, açık bir kod değildir

Bir mesaj doğrulama kodu (@def:hmsg-mac) etiket için de kontrol için de tek bir $k$ anahtarı kullanır. Bir etiketi kontrol edebilen herkes bir etiket de üretebilir. Bu yüzden bir etiket anahtarın sahibini ikna eder, başka kimseyi değil. Bob bir yargıca etiketli bir metin gösterirse yargıç onu Alice'in mi Bob'un mu yazdığını söyleyemez. Bir imza $pk$ ile doğrulanır ve $pk$ imzalama gücü vermez. Bu yüzden Bob imzalı bir metni herkese gösterebilir ve Alice, gizli anahtarı çalınmadıkça, sonradan onu inkâr edemez. Bu özelliğe inkâr edilemezlik denir. Bedeli hız ve uzunluktur: bir imzayı hesaplamak bir etiketi hesaplamaktan çok daha pahalıdır.

İkinci bir fark daha vardır. Bölüm 4, tek bir mesaj için, süresi üzerinde hiçbir sınır olmayan her saldırgana direnen kodlar kurar. Hiçbir imza şeması bunu yapamaz. Süresi sınırlı olmayan bir saldırgan, $\mathrm{Vrfy}_{pk}(m^*, \sigma) = 1$ olana kadar belirli bir uzunluktaki bütün $\sigma$ kelimelerini dener ve bu doğrulama herkese açıktır. Bu yüzden her imza şeması, saldırganın süresi üzerinde bir sınır ve bir zorluk varsayımı gerektirir. Kısım 8.2, tek yönlü bir fonksiyonun yettiğini gösterir.

## Ders kitabı RSA imzaları

İmzalar için ilk öneri, tersinden kullanılan RSA'ydı. Açık anahtar $(N, e)$, gizli anahtar $ed \equiv 1 \pmod{\lambda_C(N)}$ olmak üzere $(N, d)$'dir. $m \in \mathbb{Z}/N$ mesajının imzası $\sigma = m^d \bmod N$'dir ve doğrulama, $\sigma^e \equiv m \pmod N$ olup olmadığını sorar. Şema @lem:rsac-carmichael gereğince doğrudur: her $m$ için $\sigma^e = m^{de} \equiv m \pmod N$ olur. Ona ders kitabı RSA'sı deriz. İmzalarını taklit etmek kolaydır.

::: proposition prop:dsig-textbook-rsa (Ders kitabı RSA imzaları taklit edilebilir)
Ders kitabı RSA'sı, seçilmiş mesajlar altında taklit edilemezlik özelliğini taşımaz.

1. Bir saldırgan hiç sorgu yapmadan herhangi bir $\sigma \in \mathbb{Z}/N$ seçer ve geçerli $(\sigma^e \bmod N, \sigma)$ ikilisini döndürür.
2. $\sigma_1$ ve $\sigma_2$, $m_1$ ve $m_2$ için geçerli imzalarsa, $\sigma_1 \sigma_2 \bmod N$ de $m_1 m_2 \bmod N$ için geçerli bir imzadır. Demek ki $m$ için bir imza isteyen bir saldırgan, $m_1 m_2 \equiv m$ ve $m_1, m_2 \ne m$ olan $m_1$ ve $m_2$ için imza ister ve 1 olasılıkla kazanır.
:::

İspat @exr:dsig-textbook-rsa alıştırmasıdır. İki madde de $(\sigma_1 \sigma_2)^e = \sigma_1^e \sigma_2^e$ özdeşliğine dayanır. Birinci taklit, saldırganın seçmediği bir mesaj verir. İkincisi istediği herhangi bir mesajı verir. Tanım ikisini de kazanma sayar.

::: example ex:dsig-rsa-forgery (Örnek anahtarla bir taklit)
Bölüm 5'in örnek anahtarını alın (@ex:rsac-running-key): $N = 1\,032\,247$, $e = 3$ ve $d = 171\,703$. Saldırgan $m = 2024$ için bir imza ister, ama onu soramaz. $m_1 = 2$ ve $m_2 = 1012$ için sorar, $\sigma_1 = 2^{d} \bmod N = 147\,521$ ve $\sigma_2 = 1012^{d} \bmod N = 1\,012\,999$ imzalarını alır. Şunu döndürür:
$$ \sigma^* = 147521 \cdot 1012999 \bmod 1032247 = 227289 . $$
Doğrulama başarılı olur: $227\,289^3 \bmod 1\,032\,247 = 2024$. Bu tam olarak $2024^d \bmod N$'dir, yani imzalayanın vereceği imzadır. Birinci taklit için saldırgan $\sigma = 1000$ seçer ve $1000^3 \bmod N = 784\,904$ olduğundan geçerli $(784\,904, 1000)$ ikilisini elde eder.
:::

## Önce özet, sonra imza

Ders kitabı RSA'sı $N$'den küçük sayıları imzalar. Başka şemalar sabit bir $\ell$ uzunluğundaki kelimeleri imzalar. Uzun bir mesajı bloklara bölüp her bloğu ayrı bir imzayla imzalamak başarısız olur: saldırgan blokların sırasını değiştirir ya da bazılarını atar. Çözüm, önce mesajın özetini almaktır. Özet fonksiyonunun anahtarı, @def:hmsg-collision-resistant tanımının anahtarlı biçiminde, açık anahtarın bir parçası olur.

::: theorem thm:dsig-hash-and-sign (Önce özet, sonra imza)
$\Pi = (\mathrm{Gen}, \mathrm{Sign}, \mathrm{Vrfy})$, $\ell(\lambda)$ bitlik mesajlar için bir imza şeması ve $(\mathrm{Gen}_H, H)$, çıktıları $\ell(\lambda)$ bitlik bir özet fonksiyonu olsun. $\{0,1\}^*$ kümesindeki mesajlar için $\Pi'$ şemasını şöyle tanımlayın:

1. $\mathrm{Gen}'(1^\lambda)$, $(pk, sk) \leftarrow \mathrm{Gen}(1^\lambda)$ ve $s \leftarrow \mathrm{Gen}_H(1^\lambda)$ çeker, $pk' = (pk, s)$ ve $sk' = (sk, s)$ döndürür;
2. $\mathrm{Sign}'_{sk'}(m) = \mathrm{Sign}_{sk}(H^s(m))$;
3. $\mathrm{Vrfy}'_{pk'}(m, \sigma) = \mathrm{Vrfy}_{pk}(H^s(m), \sigma)$.

$\Pi'$ şemasına karşı her $\mathcal{A}$ saldırganı için, $\Pi$'ye karşı bir $\mathcal{B}_1$ ve özet fonksiyonuna karşı bir $\mathcal{B}_2$ saldırganı vardır; her birinin süresi yaklaşık $\mathcal{A}$'nınki kadardır ve şu sağlanır:
$$ \mathrm{Adv}_{\Pi'}(\mathcal{A}) \le \mathrm{Adv}_{\Pi}(\mathcal{B}_1) + \Pr[\mathcal{B}_2 \text{ bir çakışma bulur}] . $$ {#eq:dsig-hash-and-sign}
Demek ki $\Pi$ seçilmiş mesajlar altında taklit edilemezse ve özet fonksiyonu çakışmaya dirençliyse, $\Pi'$ de seçilmiş mesajlar altında taklit edilemezdir.
:::

::: proof
$\mathsf{Forge}_{\mathcal{A}, \Pi'}$ oyununu çalıştırın. $m_1, \dots, m_q$, $\mathcal{A}$'nın sorguları, $(m^*, \sigma^*)$ ise çıktısı olsun. $W$, $\mathcal{A}$'nın kazanması olayı; $C$, bir $i$ için $H^s(m^*) = H^s(m_i)$ olması olayı olsun. O zaman $\Pr[W] = \Pr[W \wedge C] + \Pr[W \wedge \neg C]$ olur ve iki terimi sınırlarız.

$\mathcal{B}_2$ saldırganı, çakışma oyunundan bir $s$ anahtarı alır. $(pk, sk) \leftarrow \mathrm{Gen}(1^\lambda)$ çiftini kendisi çeker, $\mathcal{A}$'ya $(pk, s)$ verir ve her $m_i$ sorgusunu $\mathrm{Sign}_{sk}(H^s(m_i))$ ile cevaplar. Bunlar gerçek oyunun anahtarları ve cevaplarıdır. $\mathcal{A}$ durduğunda $\mathcal{B}_2$, $H^s(m_i) = H^s(m^*)$ olan bir $i$ arar ve $(m_i, m^*)$ döndürür. $W \wedge C$ üzerinde $m^* \notin Q$'dur, bu yüzden $m^* \ne m_i$ olur ve ikili bir çakışmadır. Dolayısıyla $\Pr[W \wedge C] \le \Pr[\mathcal{B}_2 \text{ bir çakışma bulur}]$ olur.

$\mathcal{B}_1$ saldırganı, $\Pi$ için $\mathsf{Forge}$ oyunundan $pk$'yi alır. $s \leftarrow \mathrm{Gen}_H(1^\lambda)$ anahtarını kendisi çeker ve $\mathcal{A}$'ya $(pk, s)$ verir. Bir $m_i$ sorgusu için kendi kâhininden $H^s(m_i)$ için bir imza ister ve cevabı iletir. $\mathcal{A}$ yine gerçek oyunu görür. Sonunda $\mathcal{B}_1$, $(H^s(m^*), \sigma^*)$ döndürür. $W$ üzerinde $\mathrm{Vrfy}_{pk}(H^s(m^*), \sigma^*) = 1$ sağlanır. $\neg C$ üzerinde $H^s(m^*)$ kelimesi, $\mathcal{B}_1$'in bütün $H^s(m_i)$ sorgularından farklıdır. Demek ki $W \wedge \neg C$ üzerinde $\mathcal{B}_1$ saldırganı kazanır ve $\Pr[W \wedge \neg C] \le \mathrm{Adv}_{\Pi}(\mathcal{B}_1)$ olur.

$\mathcal{B}_1$ ve $\mathcal{B}_2$'nin her biri $\mathcal{A}$'yı bir kez çalıştırır; buna $q$ ek özet, $\mathcal{B}_2$ için ayrıca $q$ imza eklenir. @eq:dsig-hash-and-sign eşitsizliğinin sağındaki iki terim de ihmal edilebilirse sol taraf da ihmal edilebilirdir.
:::

Teorem ders kitabı RSA'sını kurtarmaz: orada $\Pi$'nin kendisi başarısızdır ve sınır hiçbir şey söylemez. $H(m)^d \bmod N$ imzası yine de doğru fikirdir. Kısım 8.3, $H$ değerleri $\mathbb{Z}/N$'nin tamamını dolduran bir rastgele kâhin olduğunda bunun güvenli olduğunu ispatlar. Çakışma direnci o ispat için fazla zayıftır, çünkü @prop:dsig-textbook-rsa içindeki çarpımsal saldırı yalnızca özetleri $H(m_1) H(m_2) \equiv H(m)$ eşitliğini sağlayan üç mesaj gerektirir ve çakışma direnci böyle mesajları yasaklamaz.

::: check chk:dsig-opening
1. @def:dsig-unforgeable içindeki oyunda saldırgan $m$ için bir imza istiyor ve ardından yeni bir geçerli $\sigma'$ ile $(m, \sigma')$ döndürüyor. Olağan biçimde kazanır mı? Güçlü biçimde kazanır mı?
2. Örnek anahtarla hangi mesajın imzası $2$'dir?
3. Bir mesaj doğrulama kodu her saldırgana karşı güvenli olabilirken bir imza şeması neden olamaz?
:::
