---
title: Son durum
source: content/C9-cryptography/11-post-quantum/08-pqcs-next.md
source_hash: "9ac4bd8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ağustos 2024'ün üç standardı yalnızca bir başlangıçtır. Anahtarlar ve mesajlar büyür, şemalar gençtir ve NIST daha fazlası üzerinde hâlâ çalışıyor. Bu kısım yeni şemaların bugünün protokollerine nasıl girdiğini, NIST'te hâlâ nelerin yolda olduğunu ve okurun nelere dikkat etmesi gerektiğini anlatır. Her standardın durumu, NIST sayfalarının 26 Aralık 2026'daki durumudur.

## Aynı anda iki anahtar değişimi

Bir KEM'den (@def:rsac-kem) anahtar değişimi basittir. İstemci yeni bir anahtar çifti üretir ve açık anahtarı gönderir. Sunucu ona bir anahtar kapsüller ve şifreli metni geri gönderir. Artık iki tarafta da aynı ortak sır vardır ve anahtar çifti çalıştırmadan sonra atılır; bu, @def:dsig-forward-secrecy tanımındaki gibi ileriye dönük gizlilik verir.

Ama birkaç yıllık bir şema olağan bir bilgisayara yenik düşebilir. Bu, yarışmanın kendisinde oldu ve iki durum öne çıkar. İmza finalistlerinden Rainbow, 1. kategori düzeyindeki gizli anahtarını, bir dizüstü bilgisayarda iki günden biraz fazla süren bir saldırıya kaptırdı ve NIST onu seçmedi [@beullens2022; @nistir8413]. Dördüncü turun bir adayı olan SIKE [@nistir8545], SIDH anahtar değişimi üzerine kurulmuştu ve Castryck ile Decru, SIDH'nin gizli anahtarını elde eden klasik bir saldırı buldu [@castryckdecru2023]. Bu yüzden ilk uygulamalar eski değişimin yerine yenisini koymaz. Eskisini ve yenisini yan yana çalıştırır.

Bir **hibrit anahtar değişimi** (hybrid key exchange), aynı mesajlarda iki anahtar değişimi yürütür ve oturum anahtarlarını iki ortak sırrın ikisinden türetir. Amaç, iki değişimden en az biri güvenliyse oturum anahtarlarının gizli kalmasıdır.

Anahtar türetme, iki sırrın $(K_1, K_2)$ ikilisine ve konuşma kaydına uygulanan rastgele bir $F$ kâhini olduğunda nedeni kısadır. Saldırganın, ihmal edilebilir bir olasılık dışında, $K_2$'yi hesaplayamadığını varsayalım. Saldırgan $F$'ye, içinde doğru $K_2$ bulunan bir nokta sormadıkça $F(K_1, K_2, \dots)$ değeri düzgün dağılımlıdır ve diğer her şeyden bağımsızdır. $q$ sorguyla ve her sorgu en çok $\epsilon$ olasılıkla doğruyken bunun olasılığı, birleşim sınırı gereğince en çok $q \epsilon$'dur. Demek ki saldırgan $K_1$'i bilse bile oturum anahtarı sözde rastgeledir. TLS'de türetme rastgele bir kâhin değil, HKDF'dir ve onun için ispatlar daha çok iş ister; bu taslak yalnızca fikri gösterir.

TLS 1.3'te böyle bir grup vardır: X25519MLKEM768 [@rfc10024]. El sıkışmanın biçimi Bölüm 8'dekidir: istemciden, payını taşıyan bir mesaj ve sunucudan bir cevap.

1. İstemcinin payı, ML-KEM-768'in 1184 baytlık kapsülleme anahtarı ve ardından 32 baytlık X25519 payıdır. 1216 bayttır.
2. Sunucunun payı, ML-KEM-768'in 1088 baytlık şifreli metni ve ardından 32 baytlık X25519 payıdır. 1120 bayttır.
3. Ortak sır, ML-KEM'in 32 baytlık sırrı ve ardından X25519'un 32 baytlık sırrıdır. 64 bayttır ve TLS 1.3'ün anahtar çizelgesine, eski değişimin $g^{ab}$ sırrının yerine girer.

ML-KEM parçası hem paylarda hem sırda önce gelir. RFC, ML-KEM sırrını önce koymasının nedenini şöyle açıklar: ML-KEM parçası onaylı şema olduğunda anahtar türetmesi NIST'in kurallarını karşılar [@rfc10024, Kısım 5]. NIST'in KEM'ler üzerine Eylül 2025 tarihli kılavuzu SP 800-227'de, kuantum sonrası bir şema ile klasik bir şemanın böyle birleşimleri hakkında bir kısım vardır [@sp800227].

Bedeli bayttır. Yalnızca X25519 ile bir değişim her yönde 32 bayt gönderir. Hibrit değişim her yönde yaklaşık 1.2 kilobayt gönderir. @fig:pqcs-sizes bu boyutları imzalarınkilerin yanında gösterir.

::: figure fig:pqcs-sizes {fig=c9-pqcs-sizes width=1.0}
Açık değerlerin ve geri gönderilen değerlerin bayt cinsinden boyutları, logaritmik ölçekte. Her şema için açık renkli çubuk açık anahtar ya da açık değer, koyu çubuk ise öbür tarafın cevabı ya da imzadır. ML-KEM, ML-DSA ve SLH-DSA'nın sayıları FIPS 203, 204 ve 205'teki sayılardır [@fips203; @fips204; @fips205]. X25519 her yönde 32 bayt gönderir [@rfc10024], bir Ed25519 imzası 64 bayttır [@rfc8032] ve RSA-3072'nin açık anahtarı, 384 baytlık modülü olarak sayılmıştır.
:::

İmzalar değişimden daha pahalıdır. Bir TLS sunucusu, her sertifikada bir açık anahtar ve bir imza bulunan bir sertifika zinciri (@def:dsig-certificate) ve konuşma kaydı üzerinde bir imza daha gönderir. ML-DSA-44 ile her açık anahtar 1312, her imza 2420 bayttır; Ed25519 için bunlar 32 ve 64'tür. Konuşma kaydı üzerinde bir imzayla birlikte iki sertifikalık bir zincirde iki açık anahtar ve üç imza vardır. ML-DSA-44 ile bu, $2 \cdot 1312 + 3 \cdot 2420 = 9884$ bayttır; Ed25519 ile ise $2 \cdot 32 + 3 \cdot 64 = 256$ bayttır. Değişimin önce, imzaların sonra geçmesinin bir nedeni budur: bir değişim bugün bir kayda karşı güvenli olmalıdır, bir imzanın ise yalnızca kontrol edildiği anda güvenli olması gerekir.

## NIST hâlâ ne yapıyor

**Falcon.** NIST, Dilithium'un verdiğinden daha küçük imzalar gerektiren uygulamalar için, Temmuz 2022'de Dilithium ve SPHINCS+'ın yanında imzalar için Falcon'u seçti. Dilithium ve Kyber gibi yapılı kafesler üzerine kuruludur [@nistpqc2022]. Standart FIPS 206 olacak. NIST'in Eylül 2025'teki konferansında planlanan adı FN-DSA idi ve NIST, ilk açık taslağın yakında geleceğini söyledi [@perlner2025]. NIST, sürecin 14 Aralık 2026'da güncellenen sayfasında FIPS 206'yı hâlâ “geliştirilmekte” olarak listeliyor [@nistpqcprocess2026].

**HQC.** NIST 11 Mart 2025'te, hata düzelten kodlardan yapılan bir KEM olan HQC'yi, “farklı bir matematiğe dayanan” bir ML-KEM yedeği olarak seçti [@nisthqc2025]. NIST yaklaşık bir yıl içinde bir taslak standart, 2027'de ise son hâlini planladı. NIST'in proje sayfası 14 Aralık 2026'da Falcon ve HQC için “o süreç devam ediyor” der [@nistpqc2026]. Kodlardan yapılan şemaların fikrini @sec:pqcs-link-d5 verir.

**Daha çok imza.** NIST, daha fazla imza şeması için ikinci bir süreç de yürütüyor. Mayıs 2026'da bunlardan dokuzunu üçüncü bir tura taşıdı: FAEST, HAWK, MAYO, MQOM, QR-UOV, SDitH, SNOVA, SQIsign ve UOV [@nistir8610].

**Anahtar başına daha az imza.** FIPS 205'in kümeleri anahtar başına $2^{64}$ imzaya izin verir. Nisan 2026 tarihli SP 800-230 taslağı, en çok $2^{24}$ mesaj imzalayan anahtarlar için, daha küçük imzaları ve daha hızlı kontrolleri olan altı SLH-DSA kümesi ekler [@sp800230ipd]. Taslak, bu kümelerin genel kullanım için onaylanmadığını söyler. Görüş bildirme süresi Haziran 2026'da kapandı.

## Nelere dikkat etmeli

Bu şemaları kullanan bir okur üç şeyi izlemelidir.

Yeni saldırılar önce gelir. Rainbow ve SIDH, bir şemanın yıllarca iyi görünüp sonra bir makalede yıkılabileceğini gösterir. Üç standardın şemaları daha çok incelendi, ama inceleme sürüyor. Parametre kümelerinde bir güvenlik payı vardır ve @sec:pqcs-opening kısmındaki kategoriler her kümenin neye ulaşması gerektiğini söyler. Hibrit bir değişim, iki parçadan birinin ansızın kırılmasına karşı korur.

Yan kanallar sonra gelir. Doğru bir şema, özensiz bir programda süre, güç ya da hatalar yoluyla anahtarını sızdırabilir. Kafes şemaları hata çeker ve değerleri reddeder; programları, sürenin gizli değerlere bağlı olmasına izin vermemelidir. @sec:pqcs-fo bir bitlik bilginin ne yapabileceğini gösterdi: ikinci şifrelemenin başarısız olup olmadığını söyleyen bir kapsül açma, saldırgana, dönüşümün ortadan kaldırdığı kâhini verir. FIPS 203 o karşılaştırmanın sonucuna, yok edilmesi gereken gizli veri der ve onun hiçbir biçimde çıktı olarak verilmesine izin vermez [@fips203].

Mesajların boyutu en son gelir. 32 baytlık anahtarlar için yapılmış bir protokol, örneğin bir mesaj artık bir pakete sığmadığında, 1200 baytlık anahtarlarla bozulabilir. Böyle sorunlar matematiğin değil, mühendisliğin sorunlarıdır, ama değişimin ne kadar hızlı olacağına onlar karar verir.

::: check chk:pqcs-next
1. Hibrit bir anahtar değişimi neden anahtar türetmeye yalnızca kuantum sonrası sırrı değil, iki ortak sırrı da koyar?
2. X25519MLKEM768'in iki payı birlikte kaç bayttır ve bunların kaçı X25519'dan gelir?
3. Falcon ve HQC'den hangisi bir imza şemasıdır ve her biri hangi matematik üzerine kuruludur?
:::
