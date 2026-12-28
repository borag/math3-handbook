---
title: Polinomlardan kodlar
source: content/C9-cryptography/04-hash-functions/02-hmsg-carter-wegman.md
source_hash: "16a5c1b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca tek bir mesaj için kullanılabilen bir kod, tek kullanımlık anahtarın gizlilik için olduğu gibi, mükemmel güvenli olabilir. Wegman ve Carter 1981'de, 1979 tarihli makalelerindeki evrensel ailelerden böyle kodlar kurdular. Fikirleri bugün yaygın olarak kullanılan iki kodda, Poly1305'te ve GCM'nin GHASH'inde yaşar. Fikir, mesajı bir polinom olarak okumak ve bu polinomun gizli bir noktadaki değerini almaktır.

$F$ bir [[finite-field|sonlu cisim]] olsun. Bir mesaj, blokları $F$ içinde olan bir $m = (m_1, \ldots, m_s)$ listesidir. $F$'nin bir elemanı olarak okunan $s$ uzunluğunu tutan bir blok ekleriz ve farklı uzunluklar farklı elemanlar versin diye $s < \lvert F \rvert$ olmasını isteriz. Şu polinoma $m$'nin mesaj polinomu deriz:
$$ P_m(x) = m_1 x^{s+1} + m_2 x^{s} + \cdots + m_s x^2 + s\,x $$ {#eq:hmsg-message-polynomial}
Derecesi en çok $s + 1$'dir, bu da uzunluk bloğuyla birlikte blokların sayısıdır; sabit terimi ise sıfırdır. Horner kuralı $P_m(k)$ değerini $s + 1$ çarpmayla hesaplar: $a = m_1$ ile başlayın, $i = 2, \ldots, s$ için $a$'nın yerine $a k + m_{i}$, sonra $a k + s$ koyun ve sonunda $k$ ile çarpın.

İki farklı mesaj farklı polinomlar verir. Uzunlukları farklıysa $x$'in katsayıları farklıdır. Uzunlukları eşitse en az bir blok farklıdır, aynı kuvvetin katsayısı da öyle. Demek ki $P_m - P_{m'}$, sabit terimi sıfır olan sıfırdan farklı bir polinomdur ve her $\delta \in F$ için $P_m - P_{m'} - \delta$ polinomu da sıfırdan farklıdır: $\delta \ne 0$ için sabit terimi $-\delta$'dır, $\delta = 0$ için ise polinom $P_m - P_{m'}$'dür.

::: definition def:hmsg-polynomial-code (Polinom doğrulama kodu)
$F$ sonlu bir cisim ve $l \ge 2$ bir tam sayı olsun. En çok $l - 1$ blokluk mesajlar üzerindeki **polinom doğrulama kodu** (polynomial authentication code), anahtar olarak düzgün dağılımla çekilen bir $(k, r) \in F \times F$ ikilisi alır. $m$'nin etiketi şudur:
$$ \mathrm{Mac}((k, r), m) = P_m(k) + r , $$ {#eq:hmsg-polynomial-code}
$\mathrm{Vrfy}$ ise etiketi yeniden hesaplar ve karşılaştırır. $r$ elemanı maske, $k$ ise noktadır.
:::

Demek ki $l$, uzunluk bloğuyla birlikte blokların sayısını ve $P_m$'nin derecesini sınırlar. Sonraki teoremin saldırganı, kendi seçebileceği bir mesajı etiketiyle birlikte görür ve sonra bir $(m^*, t^*)$ ikilisi gönderir. $(m^*, t^*) \ne (m, t)$ ise ve $t^*$, $m^*$ mesajının etiketiyse kazanır. Süresi sınırlı değildir.

::: theorem thm:hmsg-carter-wegman (Carter ve Wegman)
En çok $l - 1$ blokluk mesajlar üzerinde, $F$ üzerindeki polinom doğrulama kodu için, tek bir etiket gören her saldırgan en çok $l / \lvert F \rvert$ olasılıkla kazanır.
:::

::: proof
$m^* = m$ ise kod deterministiktir ve yegâne geçerli etiket $t$'dir, bu yüzden $t^* \ne t$ kaybeder. $m^* \ne m$ olsun. $t = P_m(k) + r$ etiketi $F$ üzerinde düzgün dağılır ve $k$'den bağımsızdır, çünkü $r$ düzgün dağılır ve $k$'den bağımsızdır. Bu yüzden saldırgan $t$'yi gördüğünde $k$ hâlâ $F$ üzerinde düzgün dağılır; $m^*$ ve $t^*$ ise yalnızca $t$'nin ve saldırganın rastgele seçimlerinin fonksiyonlarıdır. Saldırgan ancak ve ancak $P_{m^*}(k) + r = t^*$ ise kazanır. $P_m(k) + r = t$ eşitliğini çıkarın:
$$ P_{m^*}(k) - P_m(k) - (t^* - t) = 0 . $$
Sol taraf, yukarıda gördüğümüz gibi, $k$ cinsinden, derecesi en çok $l$ olan sıfırdan farklı bir polinomdur. @prop:idom-roots gereğince $F$ içinde en çok $l$ kökü vardır. Her sabit $t$ ve saldırganın her sabit seçimi için, düzgün dağılımlı $k$ noktası bu köklerden birine en çok $l / \lvert F \rvert$ olasılıkla rastlar. $t$ ve bu seçimler üzerinden alınan ortalama sınırı korur.
:::

Sınır, saldırganın süresine bağlı değildir. $\lvert F \rvert = 2^{128}$ ve en çok 1023 blokluk mesajlar için, yani uzunluk bloğuyla birlikte $l = 1024$ iken, bir taklit en çok $2^{10} / 2^{128} = 2^{-118}$ olasılıkla başarılı olur. 16 baytlık bloklardan oluşan bir gigabayt için $l \approx 2^{26}$'dır ve sınır hâlâ $2^{-102}$'dir.

İspat, kodun bir fonksiyon ailesi olarak ne olduğunu da söyler. Maskeyi sabit tutun. İki farklı mesaj için $P_m(k)$ ve $P_{m'}(k)$ değerleri en çok $l$ tane $k$ noktasında aynıdır, bu yüzden düzgün dağılımlı bir $k$ onları en çok $l / \lvert F \rvert$ olasılıkla eşit yapar. Carter ve Wegman, bu olasılık en çok bir bölü değerlerin sayısı, burada $1 / \lvert F \rvert$, olduğunda bir fonksiyon ailesine evrensel dediler [@carter1979]. Daha büyük bir $\varepsilon$ sınırıyla aile $\varepsilon$-neredeyse evrenseldir ve burada $\varepsilon = l / \lvert F \rvert$'dir. D12, evrensel aileleri fonksiyona kimsenin saldırmadığı özet tablolarında kullanır. Burada maske değeri gizler ve saldırgan $k$ hakkında hiçbir şey görmez.

::: example ex:hmsg-poly-code (1019 elemanlı bir cisim üzerinde bir polinom kodu)
$F = \mathbb{F}_{1019}$, $k = 345$ noktası, $r = 712$ maskesi ve $m = (3, 141)$ mesajı alın. Uzunluk bloğu 2'dir, bu yüzden $P_m(x) = 3x^3 + 141x^2 + 2x$ olur ve $l = 3$ yeterlidir. Horner kuralı önce $a = 3$, sonra $3 \cdot 345 + 141 = 1176 \equiv 157$, sonra $157 \cdot 345 + 2 = 54\,167 \equiv 160$ ve sonunda $160 \cdot 345 = 55\,200 \equiv 174$ verir. Etiket $174 + 712 = 886$'dır. Aynı yolla $m' = (500, 27)$ mesajı $993$ etiketini alır.

Yalnızca $(m, 886)$ ikilisini gören saldırgan $k$ hakkında hiçbir şey bilmez. Yeni mesajı için $P_{m^*}(k)$ değerini tahmin etmek zorundadır ve @thm:hmsg-carter-wegman şansını $3/1019$ ile sınırlar.
:::

$(k, r)$ anahtarı tek bir mesaj içindir. Birçok mesaj için maske değişmelidir, nokta ise kalabilir. Wegman ve Carter'ın kodu [@wegman1981] maskeyi bir $F_{k'}$ sözde rastgele fonksiyonundan ve hiç tekrarlanmayan bir $n$ nonce'undan alır: $m$'nin etiketi $(n, P_m(k) + F_{k'}(n))$'dir. Maskeler gerçekten rastgele olsaydı her etiket, @def:hmsg-polynomial-code içindeki kodun aynı noktayla bir kullanımı olurdu ve yukarıdaki ispat her taklit girişimini yaklaşık $l / \lvert F \rvert$ ile sınırlardı. Sözde rastgele bir fonksiyonla, $F$'ye karşı avantaj bu sınıra eklenir [@bonehshoup2023, Bölüm 7]. Poly1305, $2^{130} - 5$ asalının cisminde, 16 baytlık bloklarla ve bir şifreden gelen bir maskeyle çalışır [@rfc8439]. GHASH, $2^{128}$ elemanlı cisimde çalışır [@dworkin2007]. Kısım 4.8 ikisine de geri döner.

Her şey tek bir koşula dayanır: hiçbir nonce tekrarlanamaz. İki farklı mesaj aynı maskeyle etiketlenirse etiketlerin farkı maskeyi yok eder.

::: proposition prop:hmsg-nonce-reuse (Tekrarlanan bir nonce noktayı verir)
$m \ne m'$, en çok $l - 1$ blokluk mesajlar olsun ve aynı $(k, r)$ anahtarı altındaki etiketleri $t = P_m(k) + r$ ve $t' = P_{m'}(k) + r$ olsun. O zaman $k$, derecesi en çok $l$ olan ve sıfırdan farklı olan şu polinomun bir köküdür:
$$ D(x) = P_m(x) - P_{m'}(x) - (t - t') $$ {#eq:hmsg-nonce-difference}
$m$, $m'$, $t$ ve $t'$'yü bilen bir saldırgan, herhangi bir yeni mesaj için bir etiketi en az $1/l$ olasılıkla taklit edebilir.
:::

İspat @exr:hmsg-nonce-reuse alıştırmasıdır. Rastgeleleştirilmiş bir algoritma, $D$'nin köklerini $l$ ve $\log \lvert F \rvert$ cinsinden polinom olan bir beklenen sürede bulur [@rabin1980fields]. Küçük bir cisimde saldırgan bütün noktaları dener.

::: example ex:hmsg-nonce-reuse (Tekrarlanan bir nonce'tan sonra nokta)
@ex:hmsg-poly-code içinde iki etiket aynı maskeyi kullandı. Saldırgan $D(x) = P_m(x) - P_{m'}(x) - (886 - 993)$ polinomunu kurar. 1019 modülüne göre bu şudur:
$$ D(x) = 522 x^3 + 114 x^2 + 107 , $$
çünkü $3 - 500 \equiv 522$, $141 - 27 = 114$ ve $993 - 886 = 107$'dir. Doğrusal terimler birbirini götürür, çünkü iki mesaj da iki blokludur. 1019 noktanın hepsini denemek, derecenin izin verdiği sayıda, üç kök verir: $345$, $490$ ve $664$; @fig:hmsg-polynomials bunları gösterir. Her kök bir $r = t - P_m(x)$ maskesi verir; bunlar sırasıyla $712$, $1016$ ve $433$'tür. Saldırgan üç ikiliden birini seçer ve onunla herhangi bir mesajı etiketler; $1/3$ olasılıkla haklı çıkar. Aynı maskeli üçüncü bir mesaj genellikle geriye tek bir aday bırakır.
:::

::: figure fig:hmsg-polynomials {fig=c9-hmsg-polynomials width=0.95}
1019 elemanlı cisim üzerinde iki mesaj polinomu, 1019 $x$ noktasının hepsi için: $m = (3, 141)$ için $P_m(x)$ küçük mavi noktalarla, $m' = (500, 27)$ ve $\delta = 912$ için $P_{m'}(x) + \delta$ daha büyük turuncu noktalarla gösterilmiştir. İkisinin de derecesi 3'tür. Halkayla işaretlenmiş üç noktada, $x = 345, 490, 664$ için aynı değeri alırlar, başka hiçbir noktada almazlar.
:::

Saldırı zayıf bir cisim gerektirmez. $2^{128}$ elemanlı cisimde de aynı biçimde işler; orada tek blokluk iki mesaj, $c \ne 0$ olmak üzere $c x^2 = \delta$ denklemini verir. Kare alma bu cismin birebir örten bir dönüşümüdür, bu yüzden denklemin tek bir çözümü vardır ve saldırgan noktayı elde eder. GCM ve ChaCha20-Poly1305 standartlarının bir anahtar altında bir nonce'un ikinci kez kullanılmasını yasaklamasının nedeni budur [@dworkin2007; @rfc8439].

::: pitfall pit:hmsg-one-time (Tek mesajlık bir kod)
@thm:hmsg-carter-wegman tek bir etiketten söz eder. Aynı maskeli iki etiket, iki mesaj da dürüst olsa ve saldırgan hiçbirini seçmemiş olsa bile, @prop:hmsg-nonce-reuse gereğince noktayı açığa çıkarır.
:::

::: check chk:hmsg-carter-wegman
1. @ex:hmsg-poly-code içinde, $k = 345$ ve $r = 712$ ile, $m = (1, 1)$'in etiketini hesaplayın.
2. Polinom kodu uzunluk bloğunu neden gerektirir? Onu atın ve polinomları, dolayısıyla etiketleri aynı olan farklı uzunlukta iki mesaj verin.
3. Bir cismin $2^{64}$ elemanı vardır ve mesajlar en çok $2^{20}$ blokludur. Bir taklidin şansını sınırlayın.
:::
