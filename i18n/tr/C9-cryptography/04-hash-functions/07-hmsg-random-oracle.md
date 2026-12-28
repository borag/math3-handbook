---
title: Rastgele kâhin modeli
source: content/C9-cryptography/04-hash-functions/07-hmsg-random-oracle.md
source_hash: "36bdd9eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonraki bölümlerin birçok şeması, bir özet fonksiyonunu çakışma direncinin kapsamadığı biçimlerde kullanır. Gizli bir $x$'ten $H(x)$ olarak bir anahtar türetilir, bir mesaj $H(m)$ aracılığıyla imzalanır, bir meydan okuma bir ilk mesajın özeti olarak hesaplanır. Bu şemaların ispatları daha fazlasını gerektirir: $H(x)$ değeri, onu hesaplamamış olan herkese rastgele görünmelidir. Bellare ve Rogaway bunu bir model olarak ifade etmeyi önerdiler [@bellarerogaway1993]. İspatta özet fonksiyonu, bütün tarafların sorgulayabildiği rastgele bir fonksiyondur. Uygulamada onun yerini SHA-256 gibi gerçek bir fonksiyon alır.

::: definition def:hmsg-random-oracle (Rastgele kâhin modeli)
$\ell$ bir polinom olsun. Çıktıları $\ell(\lambda)$ bitlik bir rastgele kâhin, $x \in \{0,1\}^*$ sorgularını şöyle cevaplar: yeni bir sorgu, önceki bütün cevaplardan bağımsız ve düzgün dağılımlı bir $H(x) \in \{0,1\}^{\ell(\lambda)}$ kelimesi alır, yinelenen bir sorgu ise yine aynı cevabı alır. **Rastgele kâhin modeli**nde (random oracle model) bir şemanın algoritmalarının, meydan okuyanın ve saldırganın hepsinin aynı $H$ rastgele kâhinine erişimi vardır ve $H$'nin değerlerini yalnızca sorgularla öğrenirler. Bir oyunun olasılıkları $H$'nin cevapları üzerinden de alınır. En çok polinom sayıda sorgu yapan her verimli saldırganın bir şemanın oyunundaki avantajı ihmal edilebilirse, şema rastgele kâhin modelinde güvenlidir.
:::

Meydan okuyan, kâhini boş başlayan bir tabloyla çalıştırabilir. Bir $x$ sorgusu için tabloda $x$'i arar. $x$ oradaysa saklanan değeri döndürür; değilse düzgün dağılımlı bir $y$ çeker, $(x, y)$ ikilisini saklar ve $y$'yi döndürür. O zaman cevapların dağılımı tam olarak tanımdaki dağılımdır ve tabloda hiçbir zaman sorgu sayısından fazla ikili bulunmaz. Modeli ispatlarda yararlı yapan, bu tembel tablodur.

Rastgele bir kâhin, Kısım 4.3'ün bütün özelliklerini taşır. $q$ sorgu yapan bir saldırgan, birbirinden farklı girdilerde bağımsız ve düzgün dağılımlı $q$ değer görür, bu yüzden @prop:hmsg-birthday-attack gereğince en çok $q(q-1)/2^{\ell+1}$ olasılıkla bir çakışma bulur. Verilen bir değerin ters görüntüsü için her sorgu o değere $2^{-\ell}$ olasılıkla rastlar, bu yüzden $q$ sorgu en çok $q/2^{\ell}$ olasılıkla başarılı olur.

## Bir ispat kâhinle ne yapabilir

Modeldeki bir ispat kâhin hakkında üç olgu kullanır ve bunların her biri SHA-256 gibi gerçek bir fonksiyon için yanlıştır.

1. Kimsenin sormadığı bir değer bilinmez. Bir taraf $x$'i sorgulayana kadar $H(x)$ değeri düzgün dağılır ve oyundaki her şeyden bağımsızdır. $x$'i hiç sormayan bir saldırgan $H(x)$ hakkında, hiç görmediği bir madenî para hakkında bildiğinden fazlasını bilmez.
2. İndirgeme sorguları görür. Bir $\mathcal{A}$ saldırganını çalıştıran bir $\mathcal{B}$ indirgemesi, $\mathcal{A}$'nın kâhin sorgularını kendisi cevaplar, bu yüzden $\mathcal{A}$'nın özetini aldığı her kelimeyi görür. $\mathcal{A}$ ancak gizli bir değerin özetini aldıktan sonra kazanabiliyorsa $\mathcal{B}$ gizli değeri sorguların listesinde bulur. Buna sorguları gözlemlemek denir.
3. İndirgeme cevapları seçebilir. $\mathcal{B}$, verdiği değerlerin dağılımı doğru olduğu, yani değerler düzgün dağılımlı, bağımsız ve yinelenen bir sorgu için aynı olduğu sürece, bir sorguyu istediği herhangi bir değerle cevaplayabilir. Buna kâhini programlamak denir.

Aşağıdaki @ex:hmsg-ro-prf ikinci olguyu iş başında gösterir. Orada saldırgan, $H$'ye anahtarla başlayan bir kelime sorana kadar hiçbir fark görmez ve sorguları gözlemleyen bir indirgeme bu sorguyu görür. Üçüncü olgu, Bölüm 8'de $H(m)^d \bmod N$ RSA imzası için verilen bir ispatın özüdür. İndirgeme bir $y$ meydan okuması alır ve onun $y^d$ kökünü bulmalıdır. Saldırganın özet sorgularından birini $y$ ile, diğerlerini rastgele $r$ için $r^e$ değerleriyle cevaplar; bunların imzası olan $r$'yi bilir. İki tür cevap da düzgün dağılır, bu yüzden saldırgan rastgele bir kâhin görür. Özeti $y$ olan mesajda bir imzayı taklit ederse $y^d$'yi hesaplamış olur.

::: example ex:hmsg-ro-prf (Anahtarlı bir rastgele kâhin, sözde rastgele bir fonksiyondur)
$H$, çıktıları $\ell$ bitlik bir rastgele kâhin olsun ve bir $k \leftarrow \{0,1\}^\lambda$ anahtarı için $F_k(x) = H(k \,\|\, x)$ olsun. $\mathcal{A}$, fonksiyon kâhinini sorgulayan bir ayırt edici olsun. $H$'ye de en çok $q$ sorgu yapar. Gerçek dünyada fonksiyon kâhini $F_k$'dir. Rastgele dünyada ise $H$'den bağımsız olarak çekilen rastgele bir $R$ fonksiyonudur. 1 çıktısının iki olasılığının en çok $q/2^{\lambda}$ kadar farklı olduğunu iddia ediyoruz.

Kötü, $\mathcal{A}$'nın $H$'ye $k \,\|\, x$ biçiminde bir kelime sorması olayı olsun. Kötü gerçekleşene kadar iki dünya $\mathcal{A}$'ya aynı dağılımda cevaplar verir. Gerçek dünyada her yeni $H(k \,\|\, x)$ değeri, başka hiçbir cevabın kullanmadığı düzgün dağılımlı bir kelimedir; rastgele dünyada $R(x)$ de öyledir. Demek ki Kötü gerçekleşmedikçe dünyalar aynıdır ve fark lemması (@lem:secd-difference) farkı $\Pr[\text{Kötü}]$ ile sınırlar. Bu olasılığı, $\mathcal{A}$'nın gördüğü hiçbir şeyin $k$'ye bağlı olmadığı rastgele dünyada hesaplıyoruz. $H$'ye yapılan $q$ sorgunun her biri en çok $2^{-\lambda}$ olasılıkla $k$ ile başlar, bu yüzden $\Pr[\text{Kötü}] \le q/2^{\lambda}$ olur.

$H$ yerine SHA-256 ile aynı yapı, Kısım 4.4'teki $H(k \,\|\, m)$ kodudur ve uzunluk uzatmayla kırılır (@prop:hmsg-length-extension). İspat doğrudur, nedeni modeldir: SHA-256 bir sıkıştırma fonksiyonundan kurulmuştur, rastgele bir kâhinin ise böyle bir iç yapısı yoktur.
:::

Örnek, modelin bedelini gösterir. Modeldeki bir ispat, bir saldırının gerçek özet fonksiyonunun, rastgele bir fonksiyonda bulunmayan bir özelliğini kullanması gerektiğini gösterir. SHA-256 ve uzunluk uzatma için böyle bir özellik vardır ve modeldeki iyi bir ispat onu görmez. Bu nedenle tasarımcılar, böyle bir özelliğin işe yaradığının bilindiği kullanımlardan kaçınır: anahtarlı bir özet için $\mathrm{SHA256}(k \,\|\, m)$'yi değil, Kısım 4.5'teki HMAC'i ya da SHA-3'ü alırlar.

::: pitfall pit:hmsg-domains (İki iş için tek kâhin)
Bağımsız iki $H_1$ ve $H_2$ rastgele kâhini gerektiren bir ispat, bir şema ikisi için de aynı SHA-256'yı kullandığında geçerli değildir: saldırgan $H_1(x)$'i sorup $H_2(x)$'i öğrenebilir. Girdileri sabit bir ilk baytla ayırın: $H_1(x) = H(\texttt{01} \,\|\, x)$ ve $H_2(x) = H(\texttt{02} \,\|\, x)$. O zaman tek bir rastgele kâhinden iki rastgele kâhin elde edilir, çünkü sorguları hiç karşılaşmaz. Kısım 4.6'daki ağaçlar aynı kuralı kullanır (@exr:hmsg-tree-domains).
:::

## Bir teorem değil, bir sezgisel argüman

Gerçek bir özet fonksiyonu sabit bir programdır ve onu herkes okuyabilir. Rastgele bir kâhin ise hiçbir biçimde bir program değildir. Demek ki modeldeki bir ispat, herhangi bir gerçek şema hakkında bir ispat değildir; özet fonksiyonunu yalnızca bir kara kutu olarak kullanan hiçbir saldırının başarılı olmadığına ilişkin sezgisel bir argümandır. Canetti, Goldreich ve Halevi aradaki boşluğun tam olabileceğini gösterdiler [@canettigoldreichhalevi2004]. Rastgele kâhin modelinde güvenli olan ama kâhinin bir fonksiyon ailesiyle yapılan her gerçeklemesi için güvensiz olan imza ve şifreleme şemaları vardır.

Sade sözlerle fikirleri şudur: imzalayan önce mesajın, kullandığı özet fonksiyonunu hesaplayan bir programın metni olup olmadığını kontrol eder. Kontrol başarılı olursa imzalayan gizli anahtarını açığa çıkarır. Rastgele bir kâhinle kontrol, ihmal edilebilir bir olasılık dışında başarısız olur, çünkü hiçbir kısa program rastgele bir fonksiyonu öngöremez. Herhangi bir gerçek aileyle saldırgan, ailenin kendi programının metnini gönderir ve kontrol başarılı olur. @exr:hmsg-cgh bu argümanı ana hatlarıyla ister. Kullanımdaki şemalar mesajlarını bu yolla test etmez. Model sezgisel olarak kalır ve Kısım 4.4 ile 4.6'daki ve Bölüm 6'nın şifrelemesindeki gibi modele dayanmayan ispatlar, var oldukları yerde tercih edilir.

::: check chk:hmsg-random-oracle
1. Bir saldırgan, çıktıları 128 bitlik bir rastgele kâhine $2^{40}$ sorgu yapar. Bir çakışma bulma olasılığını sınırlayın.
2. Bir indirgeme $H(x) = y$ olarak programlamak istiyor, ama saldırgan $H(x)$'i daha önce sormuş ve başka bir değer almıştır. İndirgeme cevabı şimdi neden değiştiremez?
3. @ex:hmsg-ro-prf, $H(k \,\|\, m)$'nin sözde rastgele bir fonksiyon olduğunu ispatlar. Bu, $\mathrm{SHA256}(k \,\|\, m)$'yi neden iyi bir kod yapmaz?
:::
