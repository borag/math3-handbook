---
title: Çözümler
source: content/C9-cryptography/05-rsa-encryption/solutions.md
source_hash: "25ce6fed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rsac-opening
1. $10^3 = 1000 < N$ olduğu için şifreli metin $c = 1000$'dir ve $1000^{171\,703} \bmod N = 10$'dur. Burada $c$'nin tam sayı küpkökü de mesajı verir.
2. Önerme ifade edildiği biçimiyle uygulanmaz, çünkü $\mathrm{Enc}$, $r$ çeker. Ama $r$ mesaja dokunmaz. Saldırgan $c^*$'ın ikinci parçasını $m_0^e \bmod N$ ile karşılaştırır ve avantajı $\frac12$'dir. Demek ki şema CPA güvenli değildir.
3. $0.2/4 = 0.05$ verir.
:::

::: answer chk:rsac-hybrid
1. İki parça da. $\mathrm{Encaps}$ yeni rastgele seçimler yapar, bu yüzden $c_1$ ve $k$ anahtarı değişir, $c_2$ de yeni anahtar altında bir şifrelemedir.
2. Sorgu meydan okumadan sonra gelirse $(c_1^*, c_2) \ne (c_1^*, c_2^*)$ olduğu için $c_2 \ne c_2^*$'dır, bu yüzden @def:symc-cca içinde sorguya izin verilir. Meydan okumadan önce gelirse ona da izin verilir, çünkü o tanım şifre çözme sorgularına her an izin verir.
3. $2 \cdot 2^{-60} + 2^{-60} = 3 \cdot 2^{-60}$ verir.
:::

::: answer chk:rsac-assumption
1. $\lambda_C(253) = \operatorname{lcm}(10, 22) = 110$ ve $3 \cdot 37 = 111$'dir, bu yüzden ters $37$'dir. $\varphi(N) = 220$ modülünde ters $147$'dir, çünkü $3 \cdot 147 = 441 = 2 \cdot 220 + 1$'dir. Farklıdırlar, ama $147 \equiv 37 \pmod{110}$'dur.
2. $t$ üssü tek sayıdır, bu yüzden $a^t = (-1)^t = N - 1$'dir ve karesi 1'dir. İlk 1'den önceki terim $N - 1$'dir, bunu da adım 9 dışarıda bırakır. İspatta $u_p = u_q = 1$'dir.
3. Üç asalla @prop:qres-mod-n-count gereğince sekiz: 3, 5 ve 7 modüllerinin her birinde ayrı ayrı $x \equiv \pm 1$. Örneğin $71 \equiv (-1, 1, 1)$ ve $76 \equiv (1, 1, -1)$'dir; $71^2 = 5041 = 48 \cdot 105 + 1$ ve $76^2 = 5776 = 55 \cdot 105 + 1$'dir.
:::

::: answer chk:rsac-textbook
1. $343\,000 = 70^3 < N$'dir, bu yüzden mesaj tam sayı küpkökü olan $70$'tir.
2. $5 m_b \bmod N$ alır ve $5^{-1} \bmod N = 412\,899$ ile çarpar.
3. İspat $m^3 < M$ gerektirir. Daha büyük $m$ için $X$ kalanı yalnızca $m^3 \bmod M$'dir ve küpkökü $m$ değildir. Ayrıca birinci kullanıcının mesaj uzayı $\mathbb{Z}/N_1\mathbb{Z}$'dir, bu yüzden bu kullanıcı $m \ge N_1$'i zaten alamaz.
:::

::: answer chk:rsac-small-exponents
1. $N^{1/4}/3 \approx 10.62$'dir, bu yüzden $d = 9$ ve $d = 10$ onu sağlar, $d = 11$ sağlamaz.
2. $\varphi(N) = N - (p + q - 1) < N$'dir ve $1\,177\,389 > N$'dir.
3. Bitlerin yaklaşık üçte biri, $2048/3 \approx 682$; $\epsilon > 0$ için biraz daha az.
:::

::: answer chk:rsac-padding
1. $4048$ noktası $2024$ değildir, bu yüzden modelde $H(4048)$, $H(2024)$'ten bağımsız, düzgün dağılımlı bir kelimedir. $4048 = 2 \cdot 2024$ bağıntısını kullanmak için saldırganın $c^*$'ın $2024$ kökünü bilmesi gerekir ve $H(2024)$ sorgusu ispattaki $Q$ olayıdır.
2. $T[c]$ cevabını verir ve kayıt yeniyse onu çeker. $u \equiv c^d$ olan sonraki bir $u$ sorgusu $T[u^e \bmod N] = T[c]$'yi, yani aynı kaydı alır.
3. $n = 2048 - 256 - 256 = 1536$ bit. Terim $2^{40}/2^{256} = 2^{-216}$'dır.
:::

::: answer chk:rsac-rabin
1. Tersinir $2$, $5$, $16$ ve $19$ elemanları. $2, 5$ çifti $x, -x$ biçiminde değildir ve $\gcd(5 - 2, 21) = 3$'tür.
2. $1\,048\,565 = N - 2024 \equiv -2024$ ve $(-x)^2 = x^2$'dir.
3. @exr:rsac-gm-xor gereğince $792\,560$ çarpımı $0 \oplus 1 = 1$'i şifreler. Gerçekten $792\,560^{509} \bmod 1019 = 1018 = -1$'dir.
:::

::: answer chk:rsac-factoring
1. $N \equiv 2 \pmod{13}$'tür ve $13 \equiv 5 \pmod 8$ olduğu için 2, 13 modülünde kare değildir. Demek ki $(N/13) = -1$'dir ve 13 hiçbir $Q(x)$ değerini bölmez.
2. $1006$'daki bağıntı: $6237 = 3^4 \cdot 7 \cdot 11$ ve 3'ün üssü olan 4 çifttir.
3. Evet. Mertebelerdeki 2'nin üsleri $1018 = 2 \cdot 509$ için 1, $253$ için 0'dır ve farklıdır.
:::

## Alıştırmalar

::: solution exr:rsac-running-key
1. $c = 123\,456^3 \bmod 1\,032\,247 = 767\,038$.
2. $c \bmod 1019 = 750$ ve $c \bmod 1013 = 197$. O zaman $m_1 = 750^{679} \bmod 1019 = 157$ ve $m_2 = 197^{675} \bmod 1013 = 883$ olur. Sonra $h = 849 \cdot (157 - 883) \bmod 1019 = 121$ ve $m = 883 + 121 \cdot 1013 = 123\,456$ olur.
3. $686\,811$, 3'ün $\varphi(N)$ modülündeki tersidir ve $\varphi(N)$, $\lambda_C(N)$'nin bir katıdır; bu yüzden $3 \cdot 686\,811 \equiv 1 \pmod{\lambda_C(N)}$ olur ve @lem:rsac-carmichael uygulanır. Kare alma ve çarpmayla $171\,703$ (18 bit, 12 tane 1) $17 + 11 = 28$ çarpmaya, $686\,811$ (20 bit, 13 tane 1) $19 + 12 = 31$ çarpmaya mal olur.
:::

::: solution exr:rsac-broadcast-numbers
$x = 221\,436$ ile başlayın. $N_2$ için adım $v = (814\,763 - 221\,436) \cdot N_1^{-1} \bmod N_2 = 7892$ ve $x = 221\,436 + 7892 \cdot 1\,050\,589 = 8\,291\,469\,824$ verir. $N_3$ için adım $v = 0$ verir, bu yüzden $X = 8\,291\,469\,824$'tür ve $M = 1\,407\,096\,829\,288\,957\,333$'tür. $X$'in tam sayı küpkökü $2024$'tür ve tam olarak $2024^3 = X$'tir. Demek ki mesaj $2024$'tür. Yalnızca $c_1$ ve $c_2$ gerekliydi, çünkü $2024^3 < N_1 N_2 = 1\,169\,294\,000\,521$'dir ve $N_3$ için adım hiçbir şeyi değiştirmedi.
:::

::: solution exr:rsac-roots-of-one
Bir kök, $a = x \bmod 1019$ olmak üzere, $b = x \bmod 1013$ ve $h = 849 (a - b) \bmod 1019$ ile $x = b + 1013 h$'dir. Dört $(a, b) = (\pm 1, \pm 1)$ ikilisi şunları verir:

- $(1, 1)$: $x = 1$ ve $\gcd(0, N) = N$.
- $(1, -1)$: $b = 1012$, $h = 678$, $x = 687\,826$ ve $\gcd(687\,825, N) = 1019$.
- $(-1, 1)$: $b = 1$, $h = 340$, $x = 344\,421$ ve $\gcd(344\,420, N) = 1013$.
- $(-1, -1)$: $x = 1\,032\,246$ ve $\gcd(1\,032\,245, N) = 1$.

Bunlar @fig:rsac-square-roots şeklinin dört köşesidir. $\pm 1$ kökleri yalnızca aşikâr bölenleri verir.
:::

::: solution exr:rsac-oaep-invert
1. $\Psi(s, t) = (s \oplus G(t \oplus H(s)),\ t \oplus H(s))$ tanımlayın. $(M, r)$'den başlayın, yani $s = M \oplus G(r)$ ve $t = r \oplus H(s)$ olsun. O zaman $t \oplus H(s) = r$ ve $s \oplus G(r) = M$ olur, bu yüzden $\Psi(s, t) = (M, r)$'dir. $(s, t)$'den başlayın ve $(M, r) = \Psi(s, t)$ alın, yani $r = t \oplus H(s)$ ve $M = s \oplus G(r)$ olsun. O zaman $M \oplus G(r) = s$ ve $r \oplus H(s) = t$ olur, bu yüzden dönüşüm $(M, r)$'yi $(s, t)$'ye gönderir. İki dönüşüm birbirinin tersidir, bu yüzden ikisi de birebir ve örtendir. @prop:owfn-feistel önermesindeki gibi, $G$ ve $H$'nin hiçbir özelliği kullanılmadı: her adım öbür parçanın bir fonksiyonunu ekler ve aynı fonksiyon onu kaldırır.

2. Bir mesaj $n = 10 - 4 - 2 = 4$ bitliktir, bu yüzden $16$ mesaj vardır. Bir $s \,\|\, t$ kelimesi kontrolü ancak ve ancak $\Psi(s, t) = (M, r)$'nin $M$ bloğu iki sıfırla bitiyorsa geçer. Böyle $2^4$ tane $M$ ve $r$'nin $2^4$ değeri vardır; madde 1'deki birebir ve örten dönüşüm, kontrolü geçen $2^8 = 256$ kelime verir. Bu, bütün kelimelerin $256/1024 = 1/4 = 2^{-k_1}$'idir. @fig:rsac-oaep şeklini çizen program bu sayımı 20 rastgele $G$, $H$ ikilisi için kontrol eder.
:::

::: solution exr:rsac-one-message
$0 \le i \le t$ için $H_i$ şu oyun olsun. $\mathcal{A}$, $pk$ alır. İkilileri teker teker gönderir ve $j$ numaralı ikili, $j \le i$ ise $\mathrm{Enc}(pk, m_1^j)$, $j > i$ ise $\mathrm{Enc}(pk, m_0^j)$ cevabını, her cevap için yeni rastgele seçimlerle alır. Seçilmiş şifreli metinli biçimde sorgular $\mathrm{Dec}(sk, c)$ alır. $\pi_i$, $\mathcal{A}$'nın $H_i$'de 1 vermesi olasılığı olsun. $t$ ikilili oyun, $b = 1$ olduğunda $H_t$, $b = 0$ olduğunda $H_0$'dır; bu yüzden @prop:secd-two-forms gereğince $\mathrm{Adv}(\mathcal{A}) = \frac12 |\pi_t - \pi_0|$'dır.

$\mathcal{B}$, $pk$ alır, $\{1, \ldots, t\}$'den düzgün dağılımla $I$ çeker ve $\mathcal{A}$'yı $pk$ ile çalıştırır. $j$ numaralı ikiliyi $\mathcal{A}$ onu gönderdiğinde cevaplar: $j < I$ için $\mathrm{Enc}(pk, m_1^j)$ ile, $j > I$ için $\mathrm{Enc}(pk, m_0^j)$ ile, ikisini de $pk$ ile hesaplayarak; $j = I$ için $(m_0^I, m_1^I)$'yi kendi meydan okuyanına gönderir ve $c^*$'ı iletir. $\mathcal{A}$, $I$ numaralı ikiliyi göndermeden durursa $\mathcal{B}$ kendi meydan okuyanına tek bir mesajın $(m, m)$ ikilisini gönderir ve cevabı yok sayar. Sonunda $\mathcal{B}$, $\mathcal{A}$'nın bitini verir. $\mathcal{A}$'yı bir kez çalıştırır ve en çok $t - 1$ şifreleme hesaplar.

Her cevap, $\mathcal{A}$'nın sorduğu anda, yeni rastgele seçimlerle yapılır ve dağılımı yalnızca $j$'ye ve ikilinin mesajlarına bağlıdır. Demek ki $\mathcal{B}$'nin meydan okuyanının biti 1 ise $\mathcal{A}$'nın gördüklerinin dağılımı $H_I$'ninkidir, bit 0 ise $H_{I-1}$'inkidir. $\mathcal{A}$ erken durursa $H_I$ ve $H_{I-1}$, gönderdiği bütün ikililere aynı cevapları verir, bu yüzden bu yine geçerlidir. @thm:secd-hybrid içindeki 2. madde gereğince
$$ \Pr[\mathcal{B} \text{ çıktısı } 1 \mid \text{bit } 1] - \Pr[\mathcal{B} \text{ çıktısı } 1 \mid \text{bit } 0] = \frac1t \sum_{i=1}^t (\pi_i - \pi_{i-1}) = \frac{\pi_t - \pi_0}{t} , $$
olur ve @prop:secd-two-forms $\mathrm{Adv}(\mathcal{B}) = \frac12 |\pi_t - \pi_0|/t = \mathrm{Adv}(\mathcal{A})/t$ verir.

Seçilmiş şifreli metinlerle $\mathcal{B}$, $\mathcal{A}$'nın her sorgusunu kendi kâhinine gönderir; kâhin, $H_i$'deki gibi $\mathrm{Dec}(sk, \cdot)$ ile cevaplar. $\mathcal{A}$'nın bir sorgusu hiçbir zaman, $\mathcal{A}$'nın bir ikiliye cevap olarak aldığı bir şifreli metin değildir. Meydan okumadan sonra $c^*$ böyle bir şifreli metindir, bu yüzden $\mathcal{B}$ hiçbir zaman $c^*$'ı sormaz ve bütün sorguları izin verilen sorgulardır. Polinom $t$ için, ihmal edilebilir bir $\mathrm{Adv}(\mathcal{B})$, ihmal edilebilir bir $\mathrm{Adv}(\mathcal{A}) = t \, \mathrm{Adv}(\mathcal{B})$ verir.
:::

::: solution exr:rsac-broadcast-general
1. $e - 1$ kez uygulanan @thm:zn-crt-map gereğince $0 \le X < M$ ve her $i$ için $X \equiv c_i \pmod{N_i}$ olan tek bir $X$ vardır ve @alg:zn-crt algoritmasının $e - 1$ adımı onu hesaplar. $m^e$ tam sayısı aynı denklikleri sağlar ve her $i$ için $m < N_i$ olduğundan $0 \le m^e < N_1 \cdots N_e = M$ olur. Demek ki tam sayılar olarak $X = m^e$'dir. $[0, N_1)$ üzerinde ikiye bölme, tam sayı $e$'inci kökünü yaklaşık $\log_2 N_1$ tane $y^e \le X$ testiyle bulur. Bir kuvvet $X$'i geçer geçmez durursa her test, $M$'den küçük sayıların en çok $2 \log_2 e$ çarpımına mal olur. Bütün adımlar $\log M$ ve $e$ cinsinden polinomdur.
2. $e = 3$, $N_1 = 1\,032\,247$, $N_2 = 1\,081\,519$ ve $m = 10^6$ alın. O zaman $m < N_1, N_2$'dir, ama $m^3 = 10^{18} > N_1 N_2 = 1\,116\,394\,743\,193$'tür. $X < N_1 N_2$ kalanı $m^3$ değildir ve küpkökü $10^{4.1}$'in altında, $m$'den uzaktadır.
3. Aynı mesajı alan 65 537 kullanıcı gerektirir. @pit:rsac-small-e bu nedenle kusurun üs olmadığını söyler: saldırı, yeterince kullanıcı verildiğinde her $e$ için işler ve onu yalnızca her şifrelemede rastgele bir seçim durdurur.
:::

::: solution exr:rsac-common-modulus
1. $\gcd(e_1, e_2) = 1$ olduğu için genişletilmiş Öklid algoritması $a e_1 + b e_2 = 1$ olan $a$ ve $b$ tam sayılarını verir ve bunlardan biri negatiftir, diyelim $b < 0$. $m$ tersinir olduğu için $c_2$ şifreli metni de tersinirdir. O zaman $c_1^a (c_2^{-1})^{-b} \equiv m^{a e_1 + b e_2} = m \pmod N$ olur. Her şey, $\log N$ cinsinden polinom sayıda çarpmaya mal olur.
2. Burada $2 \cdot 3 - 1 \cdot 5 = 1$'dir, bu yüzden $m = c_1^2 c_2^{-1} \bmod N$'dir. $c_2^{-1} = 65\,750$ ile bu, $m = 461\,920^2 \cdot 65\,750 \bmod N = 2024$ verir.
3. Hayır. $m \ne 0$ tersinir değilse $c_2$'nin tersi yoktur, ama $\gcd(c_2, N) = \gcd(m, N)$, $p$ ya da $q$'dur. O zaman saldırgan çarpanları elde eder ve şifreyi doğrudan çözer.
:::

::: solution exr:rsac-multiplicative
1. $c' = 777\,777 \cdot 27 \bmod N = 355\,039$. Cevap $c'^d = (c^*)^d \cdot 3^{ed} \equiv 3 m_b \pmod N$'dir. Demek ki $m_b = 819\,837 \cdot 3^{-1} \bmod N = 819\,837 \cdot 688\,165 \bmod N = 273\,279$'dur ve gerçekten $273\,279^3 \bmod N = 777\,777$'dir.
2. @lem:rsac-carmichael gereğince $r \mapsto r^e$ tersinir elemanların bir permütasyonudur, bu yüzden $r^e$ düzgün dağılımlı tersinir bir elemandır. Her tersinir $c^*$ için $u \mapsto c^* u$ dönüşümü de tersinir elemanların bir permütasyonudur. Demek ki $c^* r^e$, $c^*$'ın her değeri için düzgün dağılır ve $c^*$'dan bağımsızdır. Düzgün dağılımlı tersinir bir elemanın şifrelenmiş hâli de düzgün dağılımlı tersinir bir elemandır, bu yüzden sorgu, bilinmeyen bir mesajın dürüst bir şifreli metni gibi görünür.
3. Hayır. $x \mapsto N - x$ dönüşümü $N/2$'nin altındaki tersinir elemanları üstündekilere gönderir, bu yüzden tersinir elemanların tam yarısı $N/2$'nin altındadır. Saldırgan $c^* r^e \bmod N < N/2$ olana kadar $r$ çeker; madde 2 gereğince bu, ortalama 2 deneme sürer.
:::

::: solution exr:rsac-gm-xor
1. $c_i = z^{b_i} x_i^2$ yazın. O zaman $c_1 c_2 = z^{b_1 + b_2} (x_1 x_2)^2$'dir. $b_1 + b_2 \le 1$ ise bu, $w = x_1 x_2$ ile $z^{b_1 \oplus b_2} w^2$'dir. $b_1 = b_2 = 1$ ise $w = z x_1 x_2$ ile $z^0 w^2$'dir. İki durumda da $w$, sabit tersinir bir eleman çarpı $x_1$'dir ve $x_1$ düzgün dağılımlıdır, gerisinden bağımsızdır. Demek ki $w$ düzgün dağılımlı tersinir bir elemandır ve $c_1 c_2$'nin dağılımı $b_1 \oplus b_2$'nin yeni bir şifrelemesininkidir.
2. $c$'yi yeni, düzgün dağılımlı tersinir bir $x$ için $x^2$ ile çarpın. Bu, 0'ın şifrelenmiş hâliyle çarpımdır, bu yüzden madde 1 gereğince aynı bitin yeni bir şifrelemesidir. Yalnızca $N$'yi gerektirir.
3. Saldırgan $m_0 = 0$ ve $m_1 = 1$ gönderir ve $c^*$ alır. $2^2$ ile çarpım olan $c' = 4 c^* \bmod N$'nin şifresinin çözülmesini ister. $c^*$ tersinir ve $4 \not\equiv 1 \pmod N$ olduğu için sorgu $c^*$ değildir, bu yüzden ona izin verilir. $c^* = z^b x^2$ ise $c' = z^b (2x)^2$'dir ve $N$ tek sayı olduğu için $2x$ tersinirdir. Demek ki cevap $b$ bitidir ve saldırgan her zaman haklı çıkar.
4. $1\,000\,000 \cdot 967\,753 \bmod N = 792\,560$, $0 \oplus 1 = 1$'i şifreler. Euler ölçütü bununla uyuşur: $792\,560^{509} \bmod 1019 = 1018 = -1$'dir, bu yüzden 1019 modülünde kare değildir.
:::

::: solution exr:rsac-wiener-hand
1. $e/N = 826\,163/1\,300\,547$ üzerinde Öklid algoritması şunu verir:
$$ \begin{aligned} 826163 &= 0 \cdot 1300547 + 826163, & 1300547 &= 1 \cdot 826163 + 474384, \\ 826163 &= 1 \cdot 474384 + 351779, & 474384 &= 1 \cdot 351779 + 122605, \\ 351779 &= 2 \cdot 122605 + 106569, & 122605 &= 1 \cdot 106569 + 16036 . \end{aligned} $$
Demek ki $a_0, \ldots, a_5 = 0, 1, 1, 1, 2, 1$'dir. $k_{-1} = 1$, $d_{-1} = 0$, $k_{-2} = 0$ ve $d_{-2} = 1$ olan $k_i = a_i k_{i-1} + k_{i-2}$ ve $d_i = a_i d_{i-1} + d_{i-2}$ özyinelemesi $0/1$, $1/1$, $1/2$, $2/3$, $5/8$ ve $7/11$ yakınsayanlarını verir.

2. @alg:rsac-wiener testleri:

- $k_0 = 0$ olduğu için $0/1$ atlanır.
- $1/1$: $\varphi' = 826\,162$, $s = 474\,386$ ve $D = 225\,036\,874\,808$. $474\,380^2 = 225\,036\,384\,400$ ve $474\,381^2 = 225\,037\,333\,161$ olduğu için $D$ sayısı ardışık iki karenin arasındadır ve ikisine de eşit değildir, bu yüzden kare değildir.
- $1/2$: $\varphi' = 2e - 1 = 1\,652\,325$'tir; bu, $N$'den büyüktür, bu yüzden $\varphi(N)$ değildir. Test bunu doğrular: $s = -351\,777$'dir ve $D = 123\,741\,855\,541$ kare değildir.
- $2/3$: $\varphi' = (3e - 1)/2 = 1\,239\,244$, $s = 61\,304$ ve $D = 3\,752\,978\,228$. $D$, $61\,261^2 = 3\,752\,910\,121$ ile $61\,262^2 = 3\,753\,032\,644$ arasındadır, bu yüzden kare değildir.
- $5/8$: $8e - 1 = 6\,609\,303 \equiv 3 \pmod 5$'tir, bu yüzden $k_4 = 5$, $e d_4 - 1$'i bölmez.
- $7/11$: $\varphi' = (11e - 1)/7 = 9\,087\,792/7 = 1\,298\,256$, $s = 1\,300\,547 - 1\,298\,256 + 1 = 2292$ ve $D = 2292^2 - 4N = 5\,253\,264 - 5\,202\,188 = 51\,076 = 226^2$. Bu yüzden $r = 226$, $P = (2292 + 226)/2 = 1259$ ve $Q = (2292 - 226)/2 = 1033$ olur.

$1259 \cdot 1033 = 1\,300\,547$ olduğu için saldırı, $\varphi(N) = 1258 \cdot 1032 = 1\,298\,256$ ve $k = 7$ ile, $d = 11$, $p = 1259$ ve $q = 1033$ döndürür.

3. $N^{1/4} \approx 33.77$'dir, bu yüzden $N^{1/4}/3 \approx 11.26 > 11$ olur. Ondalıklar olmadan: $d < N^{1/4}/3$, $81 d^4 < N$ demektir ve $81 \cdot 11^4 = 1\,185\,921 < 1\,300\,547$'dir. Anahtar @thm:rsac-wiener sınırının içinde, kenarına yakındır. O zaman $kN - ed = 9\,103\,829 - 9\,087\,793 = 16\,036$ olur ve
$$ \left| \frac{e}{N} - \frac{k}{d} \right| = \frac{kN - ed}{dN} = \frac{16036}{14306017} \approx 0.00112 , $$
bu, @thm:rsac-wiener teoreminin ispatının öngördüğü gibi $1/(2 \cdot 11^2) = 1/242 \approx 0.00413$'ün altındadır.
:::

::: solution exr:rsac-kem-plain-hash
1. Hem $c'$ hem $c^*$, $\{0, \ldots, N - 1\}$ içindedir. Eşit olsalardı $(2x^*)^e \equiv x^{*e}$ olurdu ve kuvvet bir permütasyon olduğu için (@lem:rsac-carmichael) $2x^* \equiv x^*$, dolayısıyla $x^* \equiv 0$ olurdu; bu ise tersinir değildir. Demek ki $c' \ne c^*$'dır ve sorguya izin verilir. Cevabı $H(c'^d \bmod N)$'dir ve $c'^d \equiv (2x^*)^{ed} \equiv 2x^*$'dır, bu yüzden $k' = (2x^* \bmod N) \bmod 2^\ell$ olur. Örnek anahtar için, @ex:rsac-rsa-kem içindeki gibi $c' = 8 \cdot 461\,920 \bmod N = 598\,619$ ve $k' = 4048 \bmod 256 = 208$'dir.

2. $w = 2x^* \bmod N$ olsun. $2x^* < N$ ise $w = 2x^*$ çifttir. Aksi hâlde $N$ tek sayı olduğu için $w = 2x^* - N$ tek sayıdır. $\ell \ge 1$ olduğu için $k' = w \bmod 2^\ell$, $w$ ile aynı paritededir; demek ki $k'$'nin paritesi hangi durumun geçerli olduğunu söyler. $k'$ çiftse $k' = 2x^* \bmod 2^\ell = 2(x^* \bmod 2^{\ell - 1})$ ve $x^* \bmod 2^{\ell - 1} = k'/2$ olur. $k'$ tek sayıysa $2x^* = w + N \equiv k' + N \pmod{2^\ell}$ olur, $(k' + N) \bmod 2^\ell$ sayısı çifttir ve $x^* \bmod 2^{\ell - 1} = ((k' + N) \bmod 2^\ell)/2$ olur. Örnekte $k' = 208$ çifttir ve $x^* \bmod 128 = 104$'tür. Gerçekten $2024 = 15 \cdot 128 + 104$'tür.

3. Saldırgan $c^*$ ve $k_\beta$'yı alır, $c'$ gönderir ve madde 2 ile $v = x^* \bmod 2^{\ell - 1}$'i hesaplar. $k_\beta \bmod 2^{\ell - 1} = v$ ise $\beta' = 0$, aksi hâlde $\beta' = 1$ verir. $\beta = 0$ ise $k_0 = x^* \bmod 2^\ell$'dir, bu yüzden test sağlanır ve $\beta' = 0$ olur. $\beta = 1$ ise $k_1$ düzgün dağılımlıdır ve test $2^{1 - \ell}$ olasılıkla sağlanır. Demek ki
$$ \Pr[\beta' = \beta] = \tfrac12 \cdot 1 + \tfrac12 (1 - 2^{1 - \ell}) = 1 - 2^{-\ell} , $$
olur ve avantaj $\frac12 - 2^{-\ell}$'dir.

4. Adım 1 başarısız olur. $H(x^*)$'ın yerine yeni bir $h^*$ kelimesi koyar ve değişikliği yalnızca $H$'ye yapılan $x^*$ sorgusunun gösterebileceğini öne sürer. Bu, @sec:hmsg-random-oracle kısmındaki 1. olguyu kullanır: kimsenin sormadığı bir değer düzgün dağılımlıdır ve geri kalan her şeyden bağımsızdır. $x \bmod 2^\ell$ için, kapsül açma sorgusunun açığa çıkardığı $H(2x^*)$ değeri $H(x^*)$'ın $\ell - 1$ bitini belirler. Adım 3 de başarısız olur, çünkü saldırgan $H$'yi kendisi hesaplar ve $\mathcal{B}$ hiçbir sorgu görmez.
:::

::: solution exr:rsac-rabin-redundancy
1. $c \bmod 1091 = 1054$ ve $c \bmod 1103 = 278$. $(1091 + 1)/4 = 273$ ve $(1103 + 1)/4 = 276$ ile kökler $1054^{273} \bmod 1091 = 713$ ve $278^{276} \bmod 1103 = 553$'tür. Kontrol: $713^2 \equiv 1054 \pmod{1091}$ ve $553^2 \equiv 278 \pmod{1103}$. Diğer kökler $1091 - 713 = 378$ ve $1103 - 553 = 550$'dir.

2. $1103 \equiv 12 \pmod{1091}$ ve $12 \cdot 91 = 1092$ olduğu için $1103$'ün $1091$ modülündeki tersi $91$'dir. $a = x \bmod 1091$ ve $b = x \bmod 1103$ için $h = 91(a - b) \bmod 1091$ ve $x = b + 1103 h$ alın.

- $(a, b) = (713, 553)$: $h = 91 \cdot 160 \bmod 1091 = 377$ ve $x = 416\,384$.
- $(a, b) = (378, 553)$: $h = 91 \cdot (-175) \bmod 1091 = 440$ ve $x = 485\,873$.
- $(a, b) = (713, 550)$: $h = 91 \cdot 163 \bmod 1091 = 650$ ve $x = 717\,500$.
- $(a, b) = (378, 550)$: $h = 91 \cdot (-172) \bmod 1091 = 713$ ve $x = 786\,989$.

Dördünün de $N$ modülündeki karesi $873\,854$'tür. $\pm x$ çiftleri $416\,384 + 786\,989 = N$ ve $485\,873 + 717\,500 = N$'dir.

3. Bir kökü $0 \le v < 1024$ ile $x = 1024 u + v$ olarak yazın. Bir mesaj için $x < 2^{20}$ ve $u = v$'dir. Kökler şunları verir:
$$ \begin{aligned} 416384 &= 1024 \cdot 406 + 640, & 485873 &= 1024 \cdot 474 + 497, \\ 717500 &= 1024 \cdot 700 + 700, & 786989 &= 1024 \cdot 768 + 557 . \end{aligned} $$
Dördü de $2^{20} = 1\,048\,576$'nın altındadır, ama yalnızca $717\,500$'ün yarıları eşittir. Demek ki $m = 717\,500$ ve $m_0 = 700$'dür. $x = 717\,500$ ile: $416\,384$ kökünün $1091$ modülündeki kalanı aynıdır, $713$'tür, bu yüzden $\gcd(717\,500 - 416\,384, N) = \gcd(301\,116, N) = 1091$ olur. $786\,989$ kökünün $1103$ modülündeki kalanı aynıdır, $550$'dir, bu yüzden $\gcd(717\,500 - 786\,989, N) = 1103$ olur. $485\,873 = N - 717\,500$ kökü $\gcd(485\,873 - 717\,500, N) = \gcd(231\,627, N) = 1$ aşikâr bölenini verir. Bu, @thm:rsac-rabin sonrasındaki kuraldır: tek bir $\pm x$ çiftinde olmayan iki kök çarpanları verir.

4. Mesajlar $0 \le m_0 < 1024$ olan $1025 m_0$ sayılarıdır, bu yüzden $1024$ tanedirler ve hepsi $N$'nin altındadır. $N$ modülünde düzgün dağılımlı bir sayı $1024/N \approx 1/1175$ olasılıkla bu biçimdedir ve birleşim sınırı gereğince böyle üç sayıdan en az biri en çok $3 \cdot 1024/N \approx 0.0026$ olasılıkla bu biçimdedir. Bu sezgisel bir gerekçedir, çünkü üç yanlış kök ne düzgün dağılımlıdır ne de bağımsızdır: onları $m$ ve çarpanlar belirler. Bazı $N$ için, yanlış kökleri de bu biçimde olan mesajlar bulunabilir ve o zaman alıcı karar veremez. Kural bunu yalnızca ender yapar. 10 yerine $t$ bitlik bir desenle aynı sezgisel gerekçe yaklaşık $3 \cdot 2^{-t}$ verir.
:::

::: solution exr:rsac-phi-factoring
1. $\varphi(N) = N - p - q + 1$ olduğu için toplam $s = p + q = N - \varphi(N) + 1$'dir ve $p$ ile $q$, $X^2 - sX + N$'nin kökleridir. $D = s^2 - 4N = (p - q)^2$ ile bunlar $(s \pm \sqrt D)/2$'dir. Örnek için $s = 1\,032\,247 - 1\,030\,216 + 1 = 2032$ ve $D = 4\,129\,024 - 4\,128\,988 = 36$'dır; kökler $(2032 \pm 6)/2 = 1019$ ve $1013$'tür.
2. $\varphi(N)$ için olan algoritmayı çalıştırın, cevabına madde 1'i uygulayın ve iki sayının çarpımının $N$ olduğunu kontrol edin. Bu, cevap doğru olduğunda, yani $\varepsilon$ olasılıkla, madde 1'in ek maliyetiyle $N$'yi çarpanlara ayırır. Tersine, $p$ ve $q$'dan $\varphi(N) = (p - 1)(q - 1)$ çıkar. Demek ki $\varphi(N)$'yi hesaplamak ve $N$'yi çarpanlara ayırmak eşit ölçüde zordur; bunun RSA problemi için doğru olup olmadığı bilinmiyor.
3. @alg:rsac-factor-from-d algoritmasını $ed - 1$ yerine, $2^s t$ olarak yazılan $L = \lambda_C(N)$ ile çalıştırın. @thm:rsac-factor-from-d teoreminin ispatı yalnızca $p - 1$ ve $q - 1$'in $2^s t$'yi böldüğünü kullanır ve bu, $\lambda_C(N)$'nin her katı için geçerlidir. Demek ki her tur en az $\frac12$ olasılıkla başarılı olur. Madde 1 doğrudan uygulanmaz, çünkü $g = \gcd(p - 1, q - 1)$ olmak üzere $\lambda_C(N) = \varphi(N)/g$'dir ve $g$ bilinmez. Örnek anahtar için $g = 2$'dir, ama genel olarak $g$ büyük olabilir.
:::

::: solution exr:rsac-order-bound
1. @prop:rsac-order-factoring ispatının gösterimini kullanın. Orada $a$, ancak ve ancak $v_1 = \cdots = v_k$ ise başarısız olur ve $a_i$'ler bağımsız, düzgün dağılımlı tersinir elemanlardır. $p_i^{e_i}$ modülündeki tersinir elemanlar grubu, mertebesi $2^{s_i} t_i$ çift sayısı olan devirli bir gruptur ve elemanlarının yarısında $v_i = s_i$'dir. Demek ki $v_i$'nin her değerinin olasılığı en çok $\frac12$'dir. $a_1$'i, dolayısıyla $v_1 = w$'yu sabit tutun. O zaman $i = 2, \ldots, k$ için $v_i = w$ olayları bağımsızdır ve her birinin olasılığı en çok $\frac12$'dir. Demek ki $\Pr[\text{başarısız} \mid a_1] \le 2^{-(k-1)}$'dir ve $a_1$ üzerinden ortalama $2^{1-k}$ verir.
2. $p_i \equiv 3 \pmod 4$ ve $e_i = 1$ ise tek sayı olan bir $t_i$ ile $p_i - 1 = 2 t_i$'dir, bu yüzden $v_i$, her biri tam $\frac12$ olasılıkla, 0 ya da 1'dir. O zaman $a$, ancak ve ancak bütün $v_i$'ler 0 ya da hepsi 1 ise, $2 \cdot 2^{-k} = 2^{1-k}$ olasılıkla başarısız olur.
3. $p^2$ modülündeki tersinir elemanlar grubu @prop:ord-lift-prime-power gereğince devirlidir, bu yüzden mertebesi 2 olan tek bir elemanı vardır, o da $-1$'dir. $r$ çiftse $a^{r/2}$'nin mertebesi 2'dir, bu yüzden $-1$'dir. Demek ki her tersinir eleman başarısız olur ve $1 - 2^{1-k} = 0$ sınırı da aynısını söyler.
:::

::: solution exr:rsac-crt-fault
1. $h = 849 \cdot (1005 - 1010) \bmod 1019 = 850$ ve $m' = 1010 + 850 \cdot 1013 = 862\,060$.
2. $m'^3 \bmod N = 286\,652$ ve $\gcd(461\,920 - 286\,652, N) = \gcd(175\,268, N) = 1019$'dur. Genel olarak $m'^e \equiv m^e \equiv c \pmod p$'dir. $\gcd(e, q - 1) = 1$ olduğu için $x \mapsto x^e$ dönüşümü $q$ modülünde bir permütasyondur, bu yüzden $m' \not\equiv m$, $m'^e \not\equiv c \pmod q$ verir. Demek ki $p$, $m'^e - c$'yi böler, $q$ bölmez ve gcd $p$'dir. Saldırgana yalnızca $c$, $m'$ ve açık anahtar gerekir.
3. Alıcı, cevaptan önce $m'^e \equiv c \pmod N$ olduğunu kontrol eder ve kontrol başarısız olursa hiçbir şey göndermez. Bu, $e$ üslü bir kuvvete mal olur: $e = 3$ için iki, $e = 65\,537$ için 17 çarpma; bu, şifre çözmenin iki kuvvetinden çok daha azdır.
:::

::: solution exr:rsac-self-reduction
1. $t$ kez yineleyin: düzgün dağılımlı tersinir bir $r$ çekin, $y' = y r^e \bmod N$ alın ve $x' = \mathcal{A}(y')$ elde edin. $x'^e \equiv y'$ ise $x = x' r^{-1} \bmod N$ döndürün. O zaman $x^e = x'^e r^{-e} \equiv y' r^{-e} = y$'dir, bu yüzden döndürülen her sonuç doğrudur. @exr:rsac-multiplicative içindeki 2. madde gereğince her $y'$ düzgün dağılımlı tersinir bir elemandır ve turlar bağımsızdır. Bir tur, $y' \in G$ olduğunda, yani en az $\varepsilon$ olasılıkla başarılı olur. Demek ki $t$ turun hepsi en çok $(1 - \varepsilon)^t$ olasılıkla başarısız olur.
2. $1 - \varepsilon \le e^{-\varepsilon}$ olduğu için hata en çok $e^{-\varepsilon t}$'dir; bu, $t \ge \ln(1/\delta)/\varepsilon$ için $\delta$'nın altındadır.
3. Verimli bir $\mathcal{A}$, bir anahtar için $y$'lerin $\varepsilon \ge 1/\mathrm{poly}(\lambda)$ oranını çözüyorsa $t = \lambda/\varepsilon$ tur, bu anahtar için her $y$'yi, $e^{-\lambda}$ olasılık dışında, polinom zamanda çözer. Demek ki ya her verimli algoritma $y$'lerin yalnızca ihmal edilebilir bir oranını çözer ya da bütün $y$'ler kolaydır. @def:rsac-rsa-problem içindeki düzgün dağılımlı $y$, sabit bir anahtar için en kötü $y$'ye göre hiçbir şey kaybetmez. Argüman anahtarlar arasında geçiş yapmaz.
:::

::: solution exr:rsac-sieve-step
1. 2 asalı her zaman çarpan tabanındadır. Tek sayı olan bir $p$ asalı için $(N/p)$ sembolü, $N \bmod p$, $p$ modülünde sıfırdan farklı bir kare olduğunda 1'dir. Burada $N \equiv 1 \pmod 3$, $N \equiv 4 = 2^2 \pmod 5$, $N \equiv 9 = 3^2 \pmod{11}$ ve $N \equiv 9 = 3^2 \pmod{13}$'tür, bu yüzden bu semboller 1'dir. Ama $N \equiv 3 \pmod 7$'dir ve 7 modülündeki kareler $1, 2, 4$'tür, bu yüzden $(N/7) = -1$ olur. Çarpan tabanı $\{2, 3, 5, 11, 13\}$'tür.

2. Çarpanlara ayrılışlar ve $(2, 3, 5, 11, 13)$ üzerindeki vektörler şunlardır:
$$ \begin{aligned} Q(1268) &= 495 = 3^2 \cdot 5 \cdot 11, & v_1 &= (0, 0, 1, 1, 0), \\ Q(1273) &= 13200 = 2^4 \cdot 3 \cdot 5^2 \cdot 11, & v_2 &= (0, 1, 0, 1, 0), \\ Q(1279) &= 28512 = 2^5 \cdot 3^4 \cdot 11, & v_3 &= (1, 0, 0, 1, 0), \\ Q(1313) &= 116640 = 2^5 \cdot 3^6 \cdot 5, & v_4 &= (1, 0, 1, 0, 0), \\ Q(1327) &= 153600 = 2^{11} \cdot 3 \cdot 5^2, & v_5 &= (1, 1, 0, 0, 0) . \end{aligned} $$

3. $\sum c_i v_i = 0$ olan, hepsi sıfır olmayan $c_1, \ldots, c_5 \in \mathbb{F}_2$ arıyoruz. Koordinatların her biri bir denklem verir:
$$ c_3 + c_4 + c_5 = 0, \quad c_2 + c_5 = 0, \quad c_1 + c_4 = 0, \quad c_1 + c_2 + c_3 = 0 , $$
13'ün koordinatı ise hiçbir şey vermez. Yok etme $c_4 = c_1$ ve $c_5 = c_2$, sonra $c_3 = c_4 + c_5 = c_1 + c_2$ verir ve son denklem $c_1 + c_2 + c_1 + c_2 = 0$ olur, bu da her zaman geçerlidir. Demek ki $c_1$ ve $c_2$ serbesttir, çözümler 2 boyutlu bir uzay oluşturur ve sıfırdan farklı üç çözüm şunlardır:
$$ S_1 = \{1268, 1279, 1313\}, \quad S_2 = \{1273, 1279, 1327\}, \quad S_3 = \{1268, 1273, 1313, 1327\} . $$
Burada $S_3$ ilk ikisinin toplamıdır: $1279$ iki kez geçer ve düşer.

4. $S_1$ için değerlerin çarpımı $2^{10} \cdot 3^{12} \cdot 5^2 \cdot 11^2$'dir, bu yüzden $Y = 2^5 \cdot 3^6 \cdot 5 \cdot 11 = 1\,283\,040$ olur. O zaman $1268 \cdot 1279 \equiv 14\,443$ ve $14\,443 \cdot 1313 \equiv 1\,283\,040 \pmod N$'dir, bu yüzden $X = Y$ ve $\gcd(X - Y, N) = N$ olur. Bu küme hiçbir şey vermez ve adım 9 başka birini dener.

$S_2$ için çarpım $2^{20} \cdot 3^6 \cdot 5^4 \cdot 11^2$'dir, bu yüzden $Y = 2^{10} \cdot 3^3 \cdot 5^2 \cdot 11 = 7\,603\,200 \equiv 1\,173\,884 \pmod N$ olur. O zaman $1273 \cdot 1279 \equiv 20\,838$ ve $20\,838 \cdot 1327 \equiv 327\,433$'tür, bu yüzden $X = 327\,433$ olur. Şimdi $X - Y = -846\,451 = -821 \cdot 1031$ ve $\gcd(X - Y, N) = 1031$'dir. Demek ki $N = 1031 \cdot 1559$'dur.

$S_3$ için çarpım $2^{20} \cdot 3^{10} \cdot 5^6 \cdot 11^2$'dir, bu yüzden $Y = 2^{10} \cdot 3^5 \cdot 5^3 \cdot 11 = 342\,144\,000 \equiv 1\,390\,252$ olur. Kısmi çarpımlar $6835$, $937\,710$ ve $X = 268\,524$'tür. O zaman $X - Y = -1\,121\,728 = -1088 \cdot 1031$'dir ve gcd yine $1031$'dir.

Demek ki üç kümeden ikisi çarpanı verir. Bu, @alg:rsac-quadratic-sieve sonrasındaki, bir kümenin yaklaşık yarı yarıya bir çarpan verdiği açıklamasıyla uyuşur.

5. $Q(1295) = 69\,696 = 264^2$ değeri tek başına bir karedir ve vektörü sıfırdır. $S = \{1295\}$ ile $X = 1295$ ve $Y = 264$'tür. O zaman $N = 1295^2 - 264^2 = (1295 - 264)(1295 + 264) = 1031 \cdot 1559$ ve $\gcd(X - Y, N) = 1031$ olur. Bu, Fermat yöntemidir: $p < q$ olan bir $N = pq$ sayısı, $x = (p + q)/2$ ve $y = (q - p)/2$ ile $x^2 - y^2$'dir ve burada iki çarpan birbirine yakın olduğu için $x = 1295$, $\sqrt N$'ye yakındır. $Q(x) = y^2$ olan her $x > \sqrt N$ bir $N = (x - y)(x + y)$ çarpanlara ayrılışı verir, bu yüzden $N = pq$ için böyle $x$'ler yalnızca $(p + q)/2$ ve $(N + 1)/2$'dir. Çarpanlar birbirinden uzak olduğunda ikisi de eleğin aralığının çok üzerindedir.
:::

::: solution exr:rsac-partial-message
1. Katsayıları $N$ modülüne indirgenmiş $f(x) = (m_0 + x)^3 - c$ olsun. Derecesi 3 olan monik bir polinomdur ve $f(x_0) \equiv m^3 - c \equiv 0 \pmod N$'dir. $\delta = 3$ ve $X = N^{1/3 - \epsilon}$ ile @prop:rsac-coppersmith, aralarında $x_0$ da olmak üzere $X$'in altındaki bütün kökleri, $O(\min(1/\epsilon, \log_2 N))$ boyutunda LLL'nin tek bir çalıştırmasıyla bulur. Saldırgan her kökü $m_0 + x$'in küpünü alarak test eder. Süre $\log N$ ve $1/\epsilon$ cinsinden polinomdur.
2. Şimdi $f(x) = (A + 2^j x)^3 - c$'nin baş katsayısı $2^{3j}$'dir. $N$ tek sayı olduğu için $u = 2^{-3j} \bmod N$ vardır ve $N$ modülüne indirgenmiş $g(x) = u f(x)$ moniktir, $N$ modülündeki kökleri de aynıdır. Madde 1, $g$'ye uygulanır.
3. RSA varsayımı düzgün dağılımlı tersinir bir eleman hakkındadır. Burada $m$, $N^{1/3}$'ten az elemanı olan bilinen bir kümededir; $\varphi(N) > N/2$ olduğu için bu, bütün tersinir elemanların $2N^{-2/3}$'ten küçük bir oranıdır ve ihmal edilebilirdir. Varsayım böyle bir küme hakkında hiçbir şey söylemez.
4. Sınır $N^{1/65\,537} < 2^{2048/65\,537} < 2^{0.04}$'tür, bu yüzden yalnızca $|x_0| \le 1$, yani iki bitten azı bulunur. Yöntem büyük bir $e$ için işe yarar hiçbir şey bulmaz.
:::

::: solution exr:rsac-bleichenbacher
1. Sorgu ancak $ms \bmod N$, $\{2B, \ldots, 3B - 1\}$ içindeyse uygundur. $s \le N/(3B)$ ve $m < 3B$ olduğu için $ms < N$'dir, bu yüzden $ms \bmod N = ms$ olur. $s \ge 2$ ve $m \ge 2B$ olduğu için $ms \ge 4B > 3B - 1$'dir. Demek ki sorgu uygun değildir.

2. $i$ üzerinden tümevarımla. $m$ sayısı, $M_0$'ın tek aralığı olan $[2B, 3B - 1]$ içindedir. $m$, $M_{i-1}$'deki bir $[a, b]$ içinde olsun. $s_i$ çarpanı kabul edildi, bu yüzden $c\,s_i^e \bmod N$ uygundur ve @lem:rsac-carmichael gereğince $(c\,s_i^e)^d \equiv m s_i$'dir. Demek ki @eq:rsac-conforming, $s = s_i$ ile geçerlidir. @lem:rsac-bleichenbacher gereğince @eq:rsac-bleichenbacher-r içindeki bir $r$, $m$'yi içeren bir @eq:rsac-bleichenbacher-interval aralığı verir. Bu aralık boş değildir, bu yüzden $M_i$'dedir. Algoritma yalnızca $M_i$ tek bir $[a, a]$ aralığı olduğunda durur. Bu aralık $m$'yi içerir, bu yüzden $a = m$'dir ve $s_0 = 1$'dir.

3. $M_i$'nin bir aralığı, uzunluğu $(B - 1)/s_i$ olan $[(2B + rN)/s_i, (3B - 1 + rN)/s_i]$ içindedir. $L$ uzunluğundaki bir gerçek aralık en çok $\lfloor L \rfloor + 1$ tam sayı içerir. Adım 2c'de $s_i \ge (2B + rN)/b$ ve $rN \ge 2(b s_{i-1} - 2B)$'dir. Demek ki $s_i \ge (2 b s_{i-1} - 2B)/b = 2 s_{i-1} - 2B/b$ ve $2B/b \le 1$'dir. Bu yüzden $s_i - 1 \ge 2(s_{i-1} - 1)$ olur ve böyle $j$ adımdan sonra $s_{t+j} - 1 \ge 2^j (s_t - 1)$ olur. $\lfloor (B-1)/s \rfloor = 0$, yani $s \ge B$ olduğunda bir aralık tek bir sayı içerir. Bu, $2^j (s_t - 1) \ge B - 1$ ise geçerlidir. Madde 1 gereğince $s_t \ge s_1 > N/(3B) > 85$'tir, bu yüzden $j = \lceil \log_2 ((B-1)/(s_t - 1)) \rceil$ adım yeter; bu, $\log_2 B = 8(k-2)$'den azdır. Bu, aralıkların sayısı hakkında hiçbir şey söylemez, ama artık her biri tek bir adaydır.

4. @eq:rsac-bleichenbacher-r gereğince $r$, uzunluğu
$$ \frac{(b s_i - 2B) - (a s_i - 3B + 1)}{N} = \frac{s_i (b - a) + B - 1}{N} , $$
olan bir gerçek aralıktadır, bu da sayıyı verir. $i = 1$ için $b - a = B - 1$'dir, bu yüzden $r$'nin en çok $\lfloor (s_1 + 1)(B-1)/N \rfloor + 1$, yaklaşık $s_1 B/N + 1$ değeri vardır. Her biri en çok bir aralık verir. Demek ki $s_1$ büyük olduğunda ilk çarpan kümeyi birçok parçaya bölebilir ve o zaman adım 2b gerekir.

5. $\texttt{00}\,\texttt{02}$'den sonraki 8 bayt 0 değilse ve diğer $k - 10$ bayttan biri 0 ise blok iyi biçimlidir. Baytlar bağımsız ve düzgün dağılımlıdır, bu yüzden birinci olayın olasılığı $(255/256)^8$, ikincininki $1 - (255/256)^{k-10}$'dur ve $p$ bunların çarpımıdır. $k = 32$ için $p \approx 0.969 \cdot 0.0825 \approx 0.080$'dir. $k = 128$ için $p \approx 0.969 \cdot 0.370 \approx 0.358$'dir. Modelde adım 2a'nın her sorgusu $q = pB/N$ olasılıkla uygundur, bu yüzden sorgu sayısının dağılımı, ortalaması $1/q$ olan geometrik bir dağılımdır. Bu, birinci durumda yaklaşık $53\,164/0.080 \approx 665\,000$, ikincisinde yaklaşık $65\,536/0.358 \approx 183\,000$'dir. En çok 61 047 sorgu olasılığı $1 - (1 - q)^{61\,047} \approx 1 - e^{-61\,047/665\,000} \approx 0.09$'dur. Demek ki çalıştırma şanslıydı, ama şaşırtıcı bir ölçüde değil.
:::

::: solution exr:rsac-order-compute
`Order(2, N, limit)`, $r - 1$ çarpmadan sonra $r = 46\,828$ döndürür ve `FactorWithOrder(2, N, limit)`, @ex:rsac-order-factoring içindeki gibi $1019$ ve $1013$ döndürür. $a = 3$ için mertebe, $515\,107$ çarpmadan sonra, $515\,108 = \lambda_C(N)$'dir ve $y = 3^{257\,554} \bmod N = 687\,826$, $\gcd(y - 1, N) = 1019$ ve $\gcd(y + 1, N) = 1013$ verir. $a = 6$ için mertebe, $257\,553$ çarpmadan sonra, $257\,554$'tür ve $y = 6^{128\,777} \bmod N = 344\,421$, $\gcd(y - 1, N) = 1013$ ve $\gcd(y + 1, N) = 1019$ verir. Bunu $1019$ ve $1013$ modüllerindeki mertebeler açıklar. $a = 3$ için bunlar, 2'nin üsleri 0 ve 2 olan $509$ ve $1012$'dir, bu yüzden $y \equiv 1 \pmod{1019}$ olur. $a = 6$ için, 2'nin üsleri 1 ve 0 olan $1018$ ve $253$'tür, bu yüzden $y \equiv 1 \pmod{1013}$ olur. Her durumda $\gcd(y - 1, N)$, 2'nin üssü daha küçük olan asaldır. Paketin `TestExerciseNumbers` testi bu sayıları kontrol eder.
:::

::: solution exr:rsac-lean
```lean
example (p : ℕ) [Fact p.Prime] (e d k : ℕ) (h : e * d = (p - 1) * k + 1) (x : ZMod p) :
    x ^ (e * d) = x := by
  rw [h]
  by_cases hx : x = 0
  · simp [hx]
  · rw [pow_succ, pow_mul, ZMod.pow_card_sub_one_eq_one hx, one_pow, one_mul]
```
`h` ile yeniden yazdıktan sonra hedef $x^{(p-1)k + 1} = x$'tir. $x = 0$ için üs en az 1 olduğundan iki taraf da 0'dır ve `simp` hedefi kapatır. Aksi hâlde `pow_succ`, `pow_mul` ve Fermat'nın küçük teoremi gereğince $x^{(p-1)k+1} = (x^{p-1})^k \cdot x = 1^k \cdot x = x$ olur. Bu, @lem:rsac-carmichael lemmasının ispatındaki $p$ modülündeki adımdır. İspat Lean 4 ve Mathlib ile kontrol edildi.
:::
