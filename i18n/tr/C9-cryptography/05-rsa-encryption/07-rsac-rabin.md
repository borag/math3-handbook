---
title: Küpler yerine kareler
source: content/C9-cryptography/05-rsa-encryption/07-rsac-rabin.md
source_hash: "6457fae5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

RSA probleminin çarpanlara ayırma kadar zor olup olmadığını kimse bilmiyor. Rabin 1979'da $e = 2$ üssü için cevabın bilindiğini gösterdi: $x \mapsto x^2 \bmod N$'nin tersini almak $N$'yi çarpanlara ayırmak kadar zordur [@rabin1979]. Kare alma tersinir elemanların bir permütasyonu değildir, ama bu kısım ispatı işleten şeyin dört karekök olduğunu gösterir. Sonra kareleri, anlamsal güvenliğinin ispatı olan ilk şemaya dönüştürür [@goldwassermicali1984].

## Karekökler ve çarpanlar

Tek sayı olan farklı $p$ ve $q$ asalları için $N = pq$ olsun. @prop:qres-mod-n-count gereğince $N$ modülünde kare olan her tersinir elemanın tam dört karekökü vardır. Çin kalan teoreminin koordinatlarında bunlar $(\pm r_p, \pm r_q)$'dur; burada $r_p$ ve $r_q$, $p$ ve $q$ modüllerindeki köklerdir. Demek ki kare alma, tersinir elemanları dörde bir gönderir ve tersinir elemanların dörtte biri karedir. @fig:rsac-rabin bunu $N = 21$ için gösterir.

::: figure fig:rsac-rabin {fig=c9-rsac-rabin width=0.8}
$21 = 3 \cdot 7$ modülündeki 12 tersinir eleman üzerinde $x \mapsto x^2$ dönüşümü. $1$, $4$ ve $16$ karelerinin her birinin dört kökü vardır: $1$'in kökleri $1, 8, 13, 20$, $4$'ünküler $2, 5, 16, 19$, $16$'nınkiler $4, 10, 11, 17$'dir. Bir karenin kökleri $\pm x$ çiftleri hâlinde gelir ve aynı karenin bir çift oluşturmayan iki kökü 21'in çarpanlarını verir.
:::

$p \equiv q \equiv 3 \pmod 4$ olduğunda $p$ ve $q$'nun sahibi karekökleri hızla bulur. Bir $y$ karesi için @prop:qres-root-3-mod-4, $p$ modülünde $\pm y^{(p+1)/4}$ ve $q$ modülünde $\pm y^{(q+1)/4}$ köklerini verir, @alg:zn-crt da onları birleştirir. Çarpanlar bilinmiyorsa üçüncü bir kök, @sec:rsac-assumption kısmındaki gibi, onları ele verir: $z^2 \equiv x^2 \pmod N$ ve $z \not\equiv \pm x$ ise $N$, $(z - x)(z + x)$'i böler ama iki çarpandan hiçbirini bölmez, bu yüzden $\gcd(z - x, N)$, $p$ ya da $q$'dur.

::: theorem thm:rsac-rabin (Karekökler çarpanlara ayırma kadar zordur)
Tek sayı olan farklı asallar için $N = pq$ olsun. $\mathcal{A}$, $N$ ve düzgün dağılımlı tersinir bir $x$ için $y = x^2 \bmod N$ verildiğinde, $\varepsilon$ olasılıkla $y$'nin $N$ modülündeki bir karekökünü veren bir algoritma olsun. O zaman aşağıdaki $\mathcal{B}$ algoritması, $\mathcal{A}$'nın bir çağrısıyla ve bunun dışında $\log N$ cinsinden polinom bir işle, en az $\varepsilon/2$ olasılıkla $p$ ya da $q$'yu verir.

1. $x \leftarrow \{1, \ldots, N - 1\}$ çekin. $g = \gcd(x, N) > 1$ ise $g$ verin.
2. $\mathcal{A}(N, x^2 \bmod N)$ çalıştırın ve $z$ alın.
3. $z^2 \equiv x^2$ ve $z \not\equiv \pm x \pmod N$ ise $\gcd(z - x, N)$ verin.
:::

::: proof
$u$, $x$'in tersinir olması olasılığı olsun. Tersinir değilse adım 1, $p$ ya da $q$'yu verir. Tersinirse $x$ düzgün dağılımlı bir tersinir elemandır ve $y = x^2$'nin dağılımı teoremdeki dağılımdır, bu yüzden $\mathcal{A}$, $\varepsilon$ olasılıkla $y$'nin bir $z$ kökünü döndürür. $y$'yi sabit tutun. $y$'nin dört kökünün her birinin $x$ olması eşit olasılıklıdır, çünkü her tersinir elemanın olasılığı aynıdır ve her kökün karesi $y$'dir. $\mathcal{A}$'nın girdisi $(N, y)$'dir, bu yüzden $z$, $x$'in hangi kök olduğundan bağımsızdır. $z$ bir kökse, $x$'in eşit olasılıklı dört değerinden ikisi için $x \equiv \pm z$'dir. Demek ki $y$ ve $z$'nin bir kök olduğu verildiğinde $z \not\equiv \pm x$'in olasılığı $1/2$'dir ve adım 3, teoremden önceki argüman gereğince bir çarpan verir. Hepsi birlikte $\mathcal{B}$ en az $(1 - u) + u\varepsilon/2 \ge \varepsilon/2$ olasılıkla başarılı olur.
:::

Demek ki bir anahtar üretecinden gelen $N$ sayılarını çarpanlara ayırmak zorsa hiçbir verimli algoritma $N$ modülündeki karekökleri ihmal edilebilir bir olasılıktan daha büyük bir olasılıkla bulmaz. Bu, RSA'da eksik olan türden bir ispattır. **Rabin kriptosistemi** (Rabin cryptosystem) onu kullanır. Bu, $pk = N$, $sk = (p, q)$ ve $p \equiv q \equiv 3 \pmod 4$ olan ve $m$'yi $c = m^2 \bmod N$ olarak şifreleyen şemadır. Dört kökle ve birini seçen bir kuralla, örneğin her mesajdaki sabit bir bit deseniyle, şifreyi çözer.

::: example ex:rsac-rabin (944809'un dört kökü)
İki asalı da $\equiv 3 \pmod 4$ olan $N = 1\,050\,589 = 1019 \cdot 1031$'i alın. $2024$ mesajı $c = 2024^2 \bmod N = 944\,809$ verir. Anahtarın sahibi $c \bmod 1019 = 196$ ve $196^{255} \bmod 1019 = 14$, ayrıca $c \bmod 1031 = 413$ ve $413^{258} \bmod 1031 = 993$ değerlerini hesaplar. Dört $(\pm 14, \pm 993)$ ikilisi şu kökleri verir:
$$ 2024, \quad 354626, \quad 695963, \quad 1048565 . $$ {#eq:rsac-rabin-roots}
Burada $2024 = (1005, 993)$ ve $354\,626 = (14, 993)$'tür ve $\gcd(2024 - 354\,626, N) = 1031$'dir. Ayrıca $\gcd(2024 - 695\,963, N) = 1019$'dur. $2024$ ve $1\,048\,565 = -2024$ kökleri yalnızca aşikâr bölenleri verir.
:::

@thm:rsac-rabin teoreminin ispatı aynı zamanda bir saldırıdır. Herhangi bir $c$'nin bir kökünü döndüren bir şifre çözme kâhini, $\varepsilon = 1$ olan $\mathcal{A}$ algoritmasıdır. Seçilmiş şifreli metinli oyunda bir saldırgan kendi $x$'inin karesini alır, bir kök ister ve her sorguda $1/2$ olasılıkla bir çarpan elde eder. Demek ki yalın Rabin şifrelemesi seçilmiş şifreli metinler altında güvenli değildir ve ders kitabı RSA'sı gibi deterministiktir. Güvenlik ispatı ve saldırı, iki yönde okunan aynı indirgemedir.

## Goldwasser-Micali şeması

Goldwasser ve Micali, anlamsal güvenliğinin ispatı olan ilk şemayı kurdular. Şema her seferinde bir bit şifreler. $J_N$, Jacobi sembolü $(y/N) = 1$ olan (@def:rcp-jacobi) tersinir $y$ elemanlarının kümesi, $QR_N$ ise kare olan tersinir elemanların kümesi olsun. Bir karenin sembolü 1'dir, bu yüzden $QR_N \subseteq J_N$ olur. $(y \bmod p, y \bmod q)$ koordinatlarında $J_N$ kümesi, Legendre sembolleri $(1, 1)$ ya da $(-1, -1)$ olan tersinir elemanlardan oluşur ve $QR_N$ birinci türdür. Demek ki $J_N$'nin tam yarısı $QR_N$ içindedir.

::: definition def:rsac-goldwasser-micali (Goldwasser-Micali kriptosistemi)
Bitleri şifreleyen aşağıdaki şemaya **Goldwasser-Micali kriptosistemi** (Goldwasser-Micali cryptosystem) denir.

- Gen: RSA modülleri için bir anahtar üretecinden $N = pq$ alın ve iki Legendre sembolü de $-1$ olana kadar tersinir elemanlar çekerek $J_N \setminus QR_N$'den düzgün dağılımla bir $z$ çekin. $pk = (N, z)$ ve $sk = (p, q)$ verin.
- Enc: bir $b$ biti için düzgün dağılımla tersinir bir $x$ çekin ve $c = z^b x^2 \bmod N$ verin.
- Dec: $c^{(p-1)/2} \equiv 1 \pmod p$ ise $0$, aksi hâlde $1$ verin.
:::

Şifre çözme Euler ölçütü (@thm:qres-euler-criterion) gereğince doğrudur: $x^2$, $p$ modülünde bir karedir, $z$ değildir; bu yüzden $c$, $p$ modülünde ancak ve ancak $b = 0$ ise karedir.

Jacobi sembolü bir saldırgana yardım etmez, çünkü her şifreli metin $J_N$ içindedir ve sembolü hesaplamak kolaydır (@alg:rcp-jacobi). Soru, $J_N$'nin bir elemanının kare olup olmadığıdır. **Karesel kalan varsayımı**nda (quadratic residuosity assumption) meydan okuyan, anahtar üretecinden bir $N$ ve bir $\beta$ biti alır. $\mathcal{D}$ ayırt edicisine bir $(N, y)$ ikilisi verir; $\beta = 0$ ise $y$, $QR_N$ içinde, $\beta = 1$ ise $J_N \setminus QR_N$ içinde düzgün dağılır. Sonra $\mathcal{D}$ bir $\beta'$ biti verir ve @def:secd-advantage tanımındaki gibi $\mathrm{Adv}_{QR}(\mathcal{D}) = |\Pr[\beta' = \beta] - 1/2|$'dir. Varsayım, bu avantajın her verimli $\mathcal{D}$ için ihmal edilebilir olduğudur. $N$'yi çarpanlara ayırmak, $p$ modülündeki Euler ölçütü gereğince onu kırar.

::: theorem thm:rsac-goldwasser-micali (Goldwasser-Micali şeması CPA güvenlidir)
Goldwasser-Micali şemasına karşı tek meydan okumalı, seçilmiş açık metinli oyundaki her $\mathcal{A}$ saldırganı için, çalışma süresi yaklaşık aynı olan ve şunu sağlayan bir $\mathcal{D}$ ayırt edicisi vardır:
$$ \mathrm{Adv}_{QR}(\mathcal{D}) = \tfrac12 \mathrm{Adv}(\mathcal{A}) . $$ {#eq:rsac-gm-bound}
Demek ki karesel kalan varsayımı altında şema CPA güvenlidir ve @prop:rsac-one-message gereğince birçok meydan okuma için de öyle kalır.
:::

::: proof
Mesajlar bittir. $\mathcal{A}$, $m_0 = m_1$ seçerse gördükleri $b$ bitine bağlı değildir ve tam $1/2$ olasılıkla kazanır. $\mathcal{D}$ ayırt edicisi $(N, y)$ alır. $\mathcal{A}$'ya $(N, y)$ açık anahtarını verir, $m_0$ ve $m_1$'i alır, bir $b$ biti ve tersinir bir $x$ çeker ve $c = y^{m_b} x^2 \bmod N$ gönderir. $\mathcal{A}$ bir $b'$ verdiğinde $\mathcal{D}$, $b' = b$ ise $\beta' = 1$, aksi hâlde $\beta' = 0$ verir.

$\beta = 1$ ise $y$, $J_N \setminus QR_N$ içinde düzgün dağılır, bu yüzden anahtarın ve şifreli metnin dağılımları gerçek oyundakilerdir ve $\Pr[\beta' = 1 \mid \beta = 1] = \Pr[\mathcal{A} \text{ kazanır}] = \tfrac12 \pm \mathrm{Adv}(\mathcal{A})$ olur. $\beta = 0$ ise $y$ bir karedir. $x^2$, $QR_N$ içinde düzgün dağıldığı ve $QR_N$ bir grup olduğu için $c = y^{m_b} x^2$, $b$'nin her değeri için $QR_N$ içinde düzgün dağılır. Demek ki $c$ ve anahtar $b$ hakkında hiçbir şey söylemez ve $\Pr[\beta' = 1 \mid \beta = 0] = 1/2$ olur. @prop:secd-two-forms gereğince $\mathrm{Adv}_{QR}(\mathcal{D}) = \tfrac12 |\Pr[\beta' = 1 \mid \beta = 1] - \Pr[\beta' = 1 \mid \beta = 0]| = \tfrac12 \mathrm{Adv}(\mathcal{A})$ olur.
:::

::: example ex:rsac-gm (Örnek modül altında bir bit)
$N = 1\,032\,247 = 1019 \cdot 1013$ alın. $1019 \equiv 3$ ve $1013 \equiv 5 \pmod 8$ olduğu için 2 sayısı iki asalın modülünde de kare değildir, bu yüzden $z = 2$, $J_N \setminus QR_N$ içindedir. $x = 1000$ ile $0$ biti $c = 1\,000\,000$, $1$ biti $c = 2 \cdot 10^6 \bmod N = 967\,753$ olur. Anahtarın sahibi $967\,753^{509} \bmod 1019 = 1018 = -1$ hesaplar ve bunun şifresini $1$ olarak çözer.
:::

İspatın bedeli boyuttur: her bit $N$ modülünde bütün bir elemana, yani bir bit için binlerce bite mal olur. Şemanın yararlı bir cebiri de vardır: iki şifreli metnin çarpımı, bitlerin 2 modülüne göre toplamını şifreler (@exr:rsac-gm-xor). Aynı desen, yani güvenliği bir karar problemine dayanan bir şema, Bölüm 6'da kullanışlı boyutta bir şemayla geri döner.

::: pitfall pit:rsac-rabin-cca (Bir saldırı altındaki ispat, hepsi altında bir ispat değildir)
@thm:rsac-rabin, $c = m^2$'den $m$'yi elde etmenin çarpanlara ayırma kadar zor olduğunu gösterir. Şifre çözme kâhini olan bir saldırgan hakkında hiçbir şey söylemez ve o oyunda saldırı, indirgemenin kendisidir. Karelerden kurulan bir şema da seçilmiş şifreli metinler altında ispatı olan bir dolgu gerektirir.
:::

::: check chk:rsac-rabin
1. $21$ modülünde hangi tersinir elemanların karesi $4$'tür ve bunların hangi çifti bir gcd aracılığıyla 3 çarpanını verir?
2. @ex:rsac-rabin içinde, $p$ ve $q$ modüllerinde hiçbir hesap yapmadan, $1\,048\,565$ neden $944\,809$'un bir köküdür?
3. $N = 1\,032\,247$ ve $z = 2$ olan Goldwasser-Micali şemasında $c = 1\,000\,000 \cdot 967\,753 \bmod N$, 0'ın mı yoksa 1'in mi şifrelenmiş hâlidir?
:::
