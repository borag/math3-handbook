---
title: Ders kitabı RSA'sı başarısız olur
source: content/C9-cryptography/05-rsa-encryption/04-rsac-textbook.md
source_hash: "317bcc3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$m \mapsto m^e \bmod N$ dönüşümünün tersini almak RSA varsayımı altında zordur. Doğrudan şifreleme olarak kullanıldığında yine de güvensizdir. Bu kısım nedenleri bir araya getirir. Her saldırı oyuncak sayılarda birkaç satırda işler ve her biri, güvenli bir şemada bulunmaması gereken bir özelliği gösterir.

Ders kitabı RSA'sı, @ex:rsac-running-key içindeki şemadır: $pk = (N, e)$, $sk = (N, d)$, $\mathrm{Enc}(pk, m) = m^e \bmod N$ ve $\mathrm{Dec}(sk, c) = c^d \bmod N$; mesajlar $\mathbb{Z}/N\mathbb{Z}$ içindedir, anahtarlar $\mathrm{GenRSA}$'dan gelir. İki özelliği ölümcüldür. Hiçbir rastgele seçim yapmaz. Ayrıca çarpımları korur; bütün $m_1, m_2$ için şu geçerlidir:
$$ \mathrm{Enc}(pk, m_1) \cdot \mathrm{Enc}(pk, m_2) = m_1^e m_2^e = (m_1 m_2)^e = \mathrm{Enc}(pk, m_1 m_2) \pmod N . $$ {#eq:rsac-multiplicative}

::: proposition prop:rsac-textbook-fails (Ders kitabı RSA'sı güvenli değildir)
Ders kitabı RSA'sında:

1. Tek bir şifreleme hesaplayan bir saldırganın seçilmiş açık metinli oyundaki avantajı $\frac12$'dir.
2. Hiçbir şifreleme hesaplamayan bir saldırganın aynı oyundaki avantajı $\frac12$'dir: $c = m^e \bmod N$'den $\bigl(\frac{m}{N}\bigr)$ Jacobi sembolünü bulur.
3. Tek bir şifre çözme sorgusu olan bir saldırganın seçilmiş şifreli metinli oyundaki avantajı, sıfırdan farklı mesajlardan oluşan herhangi bir ikili için $\frac12$'dir.
:::

::: proof
Madde 1, @prop:rsac-deterministic önermesidir.

Madde 2 için $e$ üssü tek sayıdır, çünkü $\gcd(e, \lambda_C(N)) = 1$'dir ve $\lambda_C(N) = \operatorname{lcm}(p - 1, q - 1)$ çifttir. @prop:rcp-jacobi-rules içindeki kurallar gereğince
$$ \Bigl(\frac{c}{N}\Bigr) = \Bigl(\frac{m^e}{N}\Bigr) = \Bigl(\frac{m}{N}\Bigr)^e = \Bigl(\frac{m}{N}\Bigr) $$
eşitlikleri her tersinir $m$ için geçerlidir, çünkü tek sayı olan $e$ için $(\pm 1)^e = \pm 1$'dir. Saldırgan $\bigl(\frac{m_0}{N}\bigr) = 1$ ve $\bigl(\frac{m_1}{N}\bigr) = -1$ olan tersinir $m_0, m_1$ elemanlarını gönderir. Böyle elemanlar vardır: $r$, $p$ modülünde karesel kalan olmayan bir sayı olsun ve $m_1$, @thm:zn-crt-map gereğince, $m_1 \equiv r \pmod p$ ve $m_1 \equiv 1 \pmod q$ olan tersinir eleman olsun. O zaman $\bigl(\frac{m_1}{N}\bigr) = \bigl(\frac{r}{p}\bigr)\bigl(\frac{1}{q}\bigr) = -1$ olur ve $m_0 = 1$ iş görür. Oyunda saldırgan $\bigl(\frac{c^*}{N}\bigr)$'yi, çarpanları gerektirmeyen @alg:rcp-jacobi ile hesaplar ve bu 1 ise $b' = 0$, aksi hâlde $b' = 1$ cevabını verir. Her zaman haklı çıkar.

Madde 3 için saldırgan iki farklı $m_0, m_1 \ne 0$ mesajı gönderir ve $c^*$ alır. $c' = -c^* \bmod N$'nin şifresinin çözülmesini ister. Bu sorguya izin verilir: $m_b \ne 0$ olduğu ve $x \mapsto x^e$ bir permütasyon olduğu için $c^* \ne 0$'dır, bu yüzden tek sayı olan $N$ için $-c^* \ne c^*$ olur. $e$ tek sayı olduğu için $c' = (-1)^e c^* = (-1)^e m_b^e = (-m_b)^e$'dir, bu yüzden cevap $-m_b \bmod N$'dir. Saldırgan bunun işaretini değiştirir, $m_b$'yi okur ve her zaman haklı çıkar.
:::

Madde 2, rastgele seçim eksikliği suçlu olmadan da bir şemanın sızdırabileceğini gösterir: $\bigl(\frac{m}{N}\bigr)$ biti her şifreli metinden çıkar. Madde 3, @eq:rsac-multiplicative eşitliğini $(-1)^e$ çarpanıyla kullanır. Başka herhangi bir $r^e$ çarpanı da işler ve o zaman cevap $r m_b$'dir.

::: example ex:rsac-textbook (Örnek anahtara üç saldırı)
Örnek anahtarla $c^* = 461\,920$, $2024$'ün şifrelenmiş hâlidir. Madde 1: $2024$'ü tahmin eden herkes $2024^3 \bmod N = 461\,920$ olduğunu kontrol eder. Madde 2: $\bigl(\frac{2024}{N}\bigr)$ ve $\bigl(\frac{461\,920}{N}\bigr)$, ikisi de 1'dir, $\bigl(\frac{3}{N}\bigr) = -1$'dir; demek ki $c^*$, 3'ün şifrelenmiş hâli değildir ve kimsenin şifre çözmesi gerekmemiştir. $r = 2$ ile madde 3: $c' = 461\,920 \cdot 2^3 \bmod N = 598\,619$ sorgusu $4048 = 2 \cdot 2024$ olarak çözülür.
:::

## Üç kullanıcıya bir mesaj

Küçük açık üsler şifrelemeyi hızlandırır ve $e = 3$ yaygın bir seçimdi. Bir gönderenin aynı $m$ mesajını $e = 3$ ve $N_1, N_2, N_3$ modülleriyle üç kullanıcı için şifrelediğini varsayalım. Saldırgan $c_i = m^3 \bmod N_i$ değerlerini görür ve hiçbir gizli anahtar görmez.

::: proposition prop:rsac-broadcast (Bir mesaj, üç modül)
$N_1, N_2, N_3$ ikişer ikişer aralarında asal, $0 \le m < \min_i N_i$ ve $c_i = m^3 \bmod N_i$ olsun. O zaman $M = N_1 N_2 N_3$ olmak üzere $m$, $(N_i, c_i)_{i = 1, 2, 3}$ ikililerinden, $\log M$ cinsinden polinom zamanda hesaplanabilir.
:::

::: proof
Çin kalan teoremi gereğince (iki kez uygulanan @thm:zn-crt-map) $0 \le X < M$ ve $i = 1, 2, 3$ için $X \equiv c_i \pmod{N_i}$ olan tek bir $X$ vardır ve @alg:zn-crt onu hesaplar. $m^3$ tam sayısı aynı üç denkliği sağlar ve her $i$ için $m < N_i$ olduğundan $0 \le m^3 < N_1 N_2 N_3 = M$ olur. Teklik gereğince yalnızca $M$ modülünde değil, tam sayılar olarak da $X = m^3$'tür. Demek ki $m$, $X$'in tam sayı küpköküdür. $[0, N_1)$ aralığında ikiye bölme onu, her biri $N_1$'den küçük bir sayının küpü olan yaklaşık $\log_2 N_1$ küple bulur. @alg:zn-crt algoritmasının adımları iki ters ile $M$'den küçük sayıların birkaç çarpımıdır, bu yüzden toplam maliyet $\log M$ cinsinden polinomdur.
:::

İspat $p$, $q$ ya da $d$'yi hiç kullanmaz ve RSA problemini hiç kırmaz. Her $c_i$ tek başına $m$'yi RSA'nın gizleyebildiği kadar iyi gizler. Üç şifreli metin birlikte $m^3$'ü, $M$ modülüne indirgemenin hiçbir şey yapmadığı bir aralıkta belirler. @exr:rsac-broadcast-general ispatı $e$ üslü $e$ kullanıcıya genişletir. Modüllerden ikisi farklıysa ama aralarında asal değilse gcd'leri ortak bir asaldır ve iki anahtar da kırılmıştır; bu daha da kötüdür. Eşit modüller, aşağıdaki ortak modül durumudur.

::: example ex:rsac-broadcast (Üç kullanıcıya 2024)
Hepsi $e = 3$ ile, $N_1 = 1\,032\,247 = 1013 \cdot 1019$, $N_2 = 1\,081\,519 = 1031 \cdot 1049$ ve $N_3 = 1\,157\,551 = 1061 \cdot 1091$ olsun. 2024 mesajı şunları verir:
$$ c_1 = 461920, \qquad c_2 = 545170, \qquad c_3 = 1089562 . $$ {#eq:rsac-broadcast-cs}
@alg:zn-crt, $x = 461\,920$ ile başlar. $N_2$ için adım $v = (545\,170 - 461\,920) \cdot N_1^{-1} \bmod N_2 = 8032$ ve $x = 461\,920 + 8032 \cdot 1\,032\,247 = 8\,291\,469\,824$ verir. $N_3$ için adım $v = 0$ verir, bu yüzden $X = 8\,291\,469\,824$'tür ve $M = 1\,292\,283\,851\,377\,800\,343$'tür. $X$'in küpkökü kesin olarak $2024$'tür. Burada iki modül yeter, çünkü $m^3 \approx 8.3 \cdot 10^{9}$ zaten $N_1 N_2 \approx 1.1 \cdot 10^{12}$'nin altındadır. Önerme üç modül gerektirir, çünkü $m$ neredeyse $\min_i N_i$ kadar büyük olabilir. @fig:rsac-broadcast büyüklükleri gösterir.
:::

::: figure fig:rsac-broadcast {fig=c9-rsac-broadcast width=0.9}
@ex:rsac-broadcast içindeki büyüklükler $\log_{10}$ ölçeğinde: $m = 2024$ mesajı, $10^6$ yakınındaki üç $N_i$ modülü, $m^3 = 8\,291\,469\,824$ küpü ve $N_1 N_2$ ile $M = N_1 N_2 N_3$ çarpımları. Küp $M$'nin altındadır, bu yüzden Çin kalan teoreminin verdiği $M$ modülündeki kalan, küpün kendisidir.
:::

## Küçük mesajlar ve ortak modüller

Aynı cebirden üç kusur daha çıkar.

- Küçük mesajlar. $m^e < N$ ise tam sayı olarak $c = m^e$'dir ve $c$'nin tam sayı $e$'inci kökü $m$'dir. $e = 3$ olan örnek anahtar için bu, bütün $m \le 101$ değerlerinde geçerlidir, çünkü $101^3 = 1\,030\,301 < N < 102^3$'tür. 2048 bitlik bir modül altında $e = 3$ ile gönderilen, simetrik bir şifrenin 128 bitlik bir anahtarı için $m^3 < 2^{384} < N$'dir ve anahtar tek bir kökle çıkar.
- Az sayıda mesaj. Mesaj “evet” ve “hayır” gibi küçük ve bilinen bir kümedense saldırgan her adayı şifreler ve karşılaştırır. Bu, @prop:rsac-textbook-fails içindeki madde 1'in gündelik kullanımıdır.
- Ortak modüller. İki kullanıcı $N$'yi paylaşıyorsa ve biri kendi $d$'sini biliyorsa, @thm:rsac-factor-from-d gereğince çarpanları bulur. Bir mesaj aralarında asal $e_1$ ve $e_2$ üsleriyle ikisine de giderse herkes onu hiçbir gizli anahtar olmadan elde eder (@exr:rsac-common-modulus).

Håstad, üç kullanıcıya saldırıyı eşit olmayan ama birbiriyle ilişkili mesajlara, örneğin her kullanıcı için farklı bir başlığı olan $m$'ye genişletti [@hastad1988]. O zaman modüller $m$ için bir polinom denklemi belirler ve kafes yöntemleri bunun küçük kökünü bulur. @sec:rsac-small-exponents bu aracı ifade eder.

Bütün bu kusurların çaresi aynıdır. Gönderen, kuvveti almadan önce, bir standardın belirlediği bir kodlamayla mesaja rastgele bitler ekler [@rfc8017, Kısım 7]. @sec:rsac-padding böyle bir kodlamayı, OAEP'yi ve rastgele kâhin modelinde ispatı olan bir mekanizmayı verir.

::: pitfall pit:rsac-small-e (Kusur küçük üs değildir)
Bu kısmın saldırıları $e = 3$ kullanır, ama kusur, eksik olan rastgeleliktir. @sec:rsac-padding kısmındaki OAEP dolgusuyla RSA, RSA problemi zor olduğunda, $e = 3$ de dâhil olmak üzere her $e$ için, rastgele kâhin modelinde seçilmiş şifreli metinler altında güvenlidir [@fujisaki2004]. $e = 65\,537 = 2^{16} + 1$ üssü de yaygındır. @prop:zn-power-cost gereğince her şifreleme için 17 çarpmaya mal olur ve @prop:rsac-broadcast içindeki yalın saldırı 65 537 kullanıcı gerektirirdi.
:::

::: check chk:rsac-textbook
1. Örnek anahtar altında $343\,000$ şifreli metni hangi mesajındır? Onu $d$ olmadan bulun.
2. @prop:rsac-textbook-fails içindeki 3. maddenin saldırganı $c' = c^* \cdot 5^3 \bmod N$ sorgusunu yapıyor. Geri ne alır ve $m_b$'yi nasıl bulur?
3. @prop:rsac-broadcast içinde $m \ge N_1$ ise ne ters gider?
:::
