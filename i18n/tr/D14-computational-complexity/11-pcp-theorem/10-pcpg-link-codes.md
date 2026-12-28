---
title: "Bağlantı: yerel testli kodlar"
source: content/D14-computational-complexity/11-pcp-theorem/10-pcpg-link-codes.md
source_hash: "06864c7a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım D5 Kodlama Teorisi cildinin okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Test etmek ve düzeltmek {#sec:pcpg-link-hadamard link=D5}

$\mathbb{F}_2^k$ üzerindeki doğrusal fonksiyonların tabloları, uzunluğu $2^k$ ve boyutu $k$ olan Hadamard kodunun (@def:rmc-hadamard-code) kelimeleridir. Demek ki @sec:pcpg-linearity bu kod üzerine bir kısımdır. İki özellik kullanıldı ve bunlar farklı sorulara cevap verir.

- *Yerel test.* Alınan kelime kodun *bir* kelimesine yakın mıdır? @thm:pcpg-blr gereğince üç harf yeterlidir.
- *Yerel çözme.* Alınan kelime kodun bir kelimesine yakındır. Bu kelimenin verilen bir yerde hangi harfi vardır, ya da mesajının hangi biti vardır? @lem:pcpg-correct ve @prop:rmc-local gereğince iki harf yeterlidir.

Uzunluğu $M$ olan bir $C$ kodu için $q$ harfli bir *yerel test*, $q$ yerin rastgele bir seçimi ve oradaki harfler için bir cevaptır. $C$'nin kelimelerini her zaman kabul eder. $C$'ye göreli uzaklığı $\eta$ olan her kelimeyi en az $\rho \, \eta$ olasılıkla reddediyorsa gücü $\rho > 0$'dır. Bu sözlerle @thm:pcpg-blr şunu söyler: Hadamard kodunun, her $k$ için, $3$ harfli ve $1$ güçlü bir yerel testi vardır. Bedeli uzunluktur. $20$ bitlik bir mesaj, bir milyondan fazla harfi olan bir kelime olur.

@def:pcpg-tester anlamında bir sınayıcı da, küçük bir hata farkıyla, böyle kodlar verir.

::: proposition prop:pcpg-tester-code (Bir sınayıcıdan bir kod) {lean="none: assignment testers are not in Mathlib"}
$C_0 \subseteq \{0, 1\}^k$ en az bir kelimesi olan bir kod olsun ve $q \geq 2$ bitli, $\rho \leq 1$ güçlü bir atama sınayıcısı verilmiş olsun. Her $\tau > 0$ için bir $M$ sayısı ve her $a \in C_0$ için, $a$'nın $M$ kopyasıyla, bir $(a, a, \dots, a, \pi_a)$ kelimesi olan bir $C$ kodu vardır ve bunlar için şunlar geçerlidir. Eklenen $\pi_a$ kısmı kelimenin en çok $\tau$ oranıdır. $q$ harfli bir rastgele test $C$'nin bütün kelimelerini kabul eder ve $C$'ye göreli uzaklığı $\eta$ olan bir kelimeyi en az $\frac{\rho}{2} (\eta - \tau)$ olasılıkla reddeder.
:::

::: proof
Tam olarak $C_0$'ı kabul eden bir devre için sınayıcıyı alın. $a \in C_0$ için $\pi_a$, $a$ için bütün kısıtları sağlayan, uzunluğu $N$ olan eklenen bir ispat olsun ve $M \geq \frac{N}{\tau k}$ seçin. Bir $(b_1, \dots, b_M, \pi)$ kelimesi için test bir para atar. Tura gelirse düzgün dağılımlı bir $i \leq M$ ve düzgün dağılımlı bir $j \leq k$ yeri alır ve $b_1$ ile $b_i$'nin $j$'deki harflerini karşılaştırır. Yazı gelirse sınayıcının düzgün dağılımla seçilen bir kısıtını $(b_1, \pi)$ üzerinde kontrol eder.

$\alpha$, $b_i$ ile $b_1$ arasındaki göreli uzaklıkların ortalaması ve $\alpha'$, $b_1$'in en yakın bir $a \in C_0$ kelimesine göreli uzaklığı olsun. Test en az $\frac12 (\alpha + \rho \alpha') \geq \frac{\rho}{2} (\alpha + \alpha')$ olasılıkla reddeder. Bütün $b_i$'lerin yerine $a$, $\pi$'nin yerine $\pi_a$ koyun. Bu, kopyalardaki harflerin en çok $\alpha + \alpha'$ oranını değiştirir; son kısım ise bütün harflerin en çok $\tau$ oranıdır. Demek ki $\eta \leq \alpha + \alpha' + \tau$ olur.
:::

Demek ki sabit sayıda soru, kelimeleri *herhangi* bir $C_0$ kodunun kelimelerinin uzun yinelemeleriyle başlayan bir kodu test edebilir. $C$'nin göreli uzaklığı, $C_0$'ınkinin en az $1 - \tau$ katıdır. @lem:pcpg-tester içindeki sınayıcımızla $\pi_a$ kısmı üstel uzunluktadır ve $M$ büyüktür. Eklenen ispatları kısa olan bir sınayıcı, yerel testi olan kısa bir kod verir. 2008'de E. Ben-Sasson ve M. Sudan, $n$ biti $n \cdot \mathrm{polylog}(n)$ bite götüren ve $\mathrm{polylog}(n)$ sorulu bir testi olan kodlar verdi [@bensassonsudan2008].

::: check chk:pcpg-link-codes
1. Hadamard kodunun $30$ bitlik bir mesaj için kelimesinin kaç harfi vardır?
2. @prop:pcpg-tester-code ispatında yineleme, $\pi_a$'yı kelimenin küçük bir kısmı yapar. Yineleme olmasaydı ne olabilirdi?
:::
