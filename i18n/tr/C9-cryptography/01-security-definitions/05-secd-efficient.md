---
title: Verimli saldırganlar
source: content/C9-cryptography/01-security-definitions/05-secd-efficient.md
source_hash: "8681aa37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Shannon'ın teoremi kısa anahtarlı her şifreyi kırar, ama bu saldırı bütün anahtarları dener. 128 bitlik anahtarlar için, saniyede $10^{18}$ anahtar deneyen bir makineye yaklaşık $1.08 \cdot 10^{13}$ yıl gerekir. Bunu yapabilen bir saldırgan yoktur. Bu yüzden saldırganın süresini sınırlarız ve sürenin anahtarın uzunluğuyla nasıl büyüdüğünü sorarız.

Bundan sonra bir şemanın her algoritması bir güvenlik parametresi $\lambda$ alır; bu, 128 gibi pozitif bir tam sayıdır. Algoritma onu $\lambda$ tane 1'den oluşan $1^\lambda$ kelimesi olarak alır, böylece girdisinin uzunluğu en az $\lambda$ olur. O zaman bir şifre bir ailedir: her $\lambda$ için bir anahtar dağılımı $\mathrm{Gen}(1^\lambda)$ ve bir mesaj kümesi $\{0, 1\}^{\ell(\lambda)}$ vardır. $\ell(\lambda)$ uzunluğu en çok $\lambda$'ya bağlı bir polinom kadardır. Bu uzunluk polinom zamanda hesaplanabilir ve üç algoritma polinom zamanda çalışır.

::: definition def:secd-efficient (Verimli saldırgan)
Bir $\mathcal{A}$ olasılıksal algoritması ve bir $p$ polinomu verilsin; $1^\lambda$ girdisiyle $\mathcal{A}$ en çok $p(\lambda)$ adımdan sonra dursun. Böyle bir polinomu olan $\mathcal{A}$ algoritmasına **verimli saldırgan** (efficient adversary) denir. Bu adım sınırı bütün $\lambda$'lar, algoritmanın bütün rastgele seçimleri ve aldığı bütün mesajlar için geçerlidir. Bütün $\lambda$'lar için aynı algoritmadır ve rastgele bir bit bir adım tutar.
:::

Verimli sözcüğünü başka algoritmalar için de aynı anlamda kullanırız. Bazı kitaplar saldırgana her $\lambda$ için bir tavsiye tablosu verir ve ona düzgün olmayan saldırgan der [@goldreich2001, Bölüm 1]. Bu bölümün ispatları böyle saldırganlar için de geçerlidir.

Tanım büyümeyi ölçer. Anahtarları, yukarı yuvarlanmış olarak $10 \log_2 \lambda$ bit olan bir şifre alın. Bu şifrenin en çok $2\lambda^{10}$ anahtarı vardır ve verimli bir saldırgan hepsini dener. $\lambda$ bitlik anahtarlarla aynı saldırı $2^\lambda$ adım sürer ve hiçbir polinom bunu sınırlamaz.

Verimli bir saldırgan yine de anahtarı tahmin edebilir ve o zaman $2^{-\lambda}$ olasılıkla haklı çıkar. Bu yüzden avantajın 0 olmasını isteyemeyiz. Polinom sayıda hiçbir denemenin görünür kılmadığı bir avantaj isteriz.

::: definition def:secd-negligible (İhmal edilebilir fonksiyon)
Pozitif tam sayılardan $[0, \infty)$ aralığına bir $\nu$ fonksiyonu verilsin. Her pozitif $c$ tam sayısı için aşağıdaki koşulu sağlayan bir $\lambda_0$ varsa $\nu$'ye **ihmal edilebilir fonksiyon** (negligible function) denir:
$$ \nu(\lambda) \le \lambda^{-c} \quad \text{her değer için: } \lambda \ge \lambda_0 . $$ {#eq:secd-negligible}
:::

$2^{-\lambda}$ fonksiyonu ihmal edilebilirdir, $2^{-\sqrt\lambda}$ de öyledir. $\lambda^{-10}$ fonksiyonu ise ihmal edilebilir değildir: koşul $c = 11$ için sağlanmaz. @fig:secd-negligible içinde $2^{-n}$, $n^{-10}$'un altına kalıcı olarak $n = 59$'da iner, $2^{-\sqrt n}$ ise ancak $n = 20\,520$'de iner. İhmal edilebilirlik büyük $\lambda$'lar hakkında bir önermedir ve $\lambda = 128$ hakkında hiçbir şey söylemez.

::: figure fig:secd-negligible {fig=c9-secd-negligible width=0.86}
Her iki eksende logaritmik ölçekle $2^{-n}$, $2^{-\sqrt n}$ ve $n^{-10}$ fonksiyonları. İlk ikisi ihmal edilebilirdir ve işaretli yerlerde $n^{-10}$'un altına geçer. Üçüncüsü ihmal edilebilir değildir.
:::

::: proposition prop:secd-negligible-rules (İhmal edilebilir fonksiyonlar için kurallar)
$\nu$ ve $\nu'$ ihmal edilebilir olsun ve $p$, bütün $\lambda \ge 1$ için $p(\lambda) \ge 0$ olan bir polinom olsun.

1. $\nu + \nu'$ ihmal edilebilirdir, $0 \le \mu \le \nu$ olan her $\mu$ fonksiyonu da öyledir.
2. $p\,\nu$ ihmal edilebilirdir.
3. $\mu_1, \mu_2, \ldots$ fonksiyonları, bütün $i$'ler için aynı $\nu$ ile, bütün $i$'ler ve bütün $\lambda$'lar için $0 \le \mu_i(\lambda) \le \nu(\lambda)$ koşulunu sağlasın. O zaman $\sum_{i \le p(\lambda)} \mu_i(\lambda)$, $\lambda$'nın fonksiyonu olarak ihmal edilebilirdir.
:::

İspatlar @exr:secd-negligible-rules alıştırmasındadır. Kurallar verimli saldırganlara uyar. Her birinin şansı ihmal edilebilir olan polinom sayıda deneme, birleşim sınırı gereğince ihmal edilebilir olasılıkla başarılı olur.

::: pitfall pit:secd-common-bound (Bütün terimler için ortak bir sınır)
Kural 3, ortak $\nu$ sınırını gerektirir. $\lambda = i$ ise $\mu_i(\lambda) = 1$, değilse $0$ olsun. Her $\mu_i$ ihmal edilebilirdir, çünkü $i + 1$'den itibaren 0'dır. Ama her $\lambda$ için $\sum_{i \le \lambda} \mu_i(\lambda) = 1$ olur. Bu yüzden $p(\lambda)$ adımlı bir hibrit argüman, bütün adımlar için ortak bir saldırgan gerektirir. Bunu @cor:secd-many-samples içindeki rastgele indis verir.
:::

::: definition def:secd-one-secure (Bir mesaj için güvenlik)
Her verimli $\mathcal{A}$ saldırganı için, @def:secd-one-message ile tanımlanan bir mesajlık oyundaki $\mathrm{Adv}(\mathcal{A})$ avantajı $\lambda$'nın fonksiyonu olarak ihmal edilebilirse, şifre bir mesaj için güvenlidir. Oyunda bütün algoritmalar $1^\lambda$ alır ve $\mathcal{A}$, $m_0, m_1 \in \{0, 1\}^{\ell(\lambda)}$ mesajlarını seçer.
:::

Mükemmel gizliliği olan bir şifre, @prop:secd-perfect-game gereğince bir mesaj için güvenlidir. Bölüm 2 ve 3, bir varsayımdan yola çıkarak, $\ell(\lambda)$ değeri $\lambda$'nın çok üstündeyken bir mesaj için güvenli olan şifreler kurar. Aynı zayıflatma iki dağılıma da uygulanır.

::: definition def:secd-indistinguishable (Hesaplamalı ayırt edilemezlik)
$X = (X_\lambda)$ ve $Y = (Y_\lambda)$ rastgele değişken aileleri olsun; burada $X_\lambda$ ve $Y_\lambda$, uzunluğu $\lambda$'ya göre en çok polinom olan kelimelerdir. Her verimli $\mathcal{D}$ ayırt edicisi için
$$ \lvert \Pr[\mathcal{D}(1^\lambda, X_\lambda) = 1] - \Pr[\mathcal{D}(1^\lambda, Y_\lambda) = 1] \rvert $$ {#eq:secd-indistinguishable}
fonksiyonu ihmal edilebilirse, bu iki aile arasında **hesaplamalı ayırt edilemezlik** (computational indistinguishability) vardır, yani aileler hesaplamalı olarak ayırt edilemez. Ayırt edici, iki aileden birinden gelen bir kelime görür.
:::

::: proposition prop:secd-indist-equivalence (Ayırt edilemez aileler için kurallar)
1. Hesaplamalı ayırt edilemezlik, uzunluğu en çok polinom olan rastgele kelimelerin aileleri üzerinde bir denklik bağıntısıdır.
2. $X$ ve $Y$ hesaplamalı olarak ayırt edilemezse ve $f$ verimli bir algoritmaysa, $f(1^\lambda, X_\lambda)$ ve $f(1^\lambda, Y_\lambda)$ de hesaplamalı olarak ayırt edilemez.
3. $\Delta(X_\lambda, Y_\lambda)$ ihmal edilebilirse, $X$ ve $Y$ hesaplamalı olarak ayırt edilemez.
:::

İspat @exr:secd-indist-equivalence alıştırmasındadır ve her sınırı adıyla belirtir. Kural 1, sabit uzunlukta bir zincire izin verir. $\lambda$ ile büyüyen bir zincir için @cor:secd-many-samples sonucunu kullanın: $X$ ve $Y$'den verimli algoritmalarla örnek alınabiliyorsa, $X$'in ve $Y$'nin $p(\lambda)$ tane bağımsız kopyası da yine ayırt edilemez. Bölüm 2'nin gösterdiği gibi, sözde rastgele üreteçler varsa kural 3'ün karşıtı yanlıştır.

Uygulamada anahtar uzunluğu sabittir ve orada büyük $\lambda$'lar hakkında bir önerme işe yaramaz. Somut bir önerme sayıları belirtir. Maliyeti $t$ olan her saldırının avantajı en çok yaklaşık $t/2^{128}$ ise, bir şemanın 128 bitlik güvenliği vardır; burada $t$, bir anahtarın denenmesi gibi adımları sayar. O zaman $2^{40}$ adımlı bir saldırının avantajı en çok yaklaşık $2^{-88}$ olur. Her ispatı, iki biçim de ondan okunabilecek şekilde ifade ederiz: önce kesin süreler ve avantajlarla, sonra verimli ve ihmal edilebilir sözcükleriyle.

::: check chk:secd-efficient
1. Bir algoritma $\lambda^{\log_2 \lambda}$ sürede çalışıyor. Bu algoritma verimli midir? $1/\lambda^{\log_2 \lambda}$ ihmal edilebilir midir?
2. Bir saldırganın avantajı, $\lambda$ 2'nin bir kuvveti olduğunda $\lambda^{-5}$, diğer durumlarda $0$'dır. Bu avantaj ihmal edilebilir midir?
3. $\{0, 1\}^{\ell(\lambda)}$ mesaj kümesinde $\ell$'nin neden en çok bir polinom kadar olması gerektiğini açıklayın.
:::
