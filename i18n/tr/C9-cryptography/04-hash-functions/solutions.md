---
title: Çözümler
source: content/C9-cryptography/04-hash-functions/solutions.md
source_hash: "e6c4c35a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hmsg-opening
1. Hayır. Olağan doğrulamada $\mathrm{Vrfy}_k(m, t') = 1$ olması için $t' = \mathrm{Mac}_k(m) = t$ olması gerekir, bu yüzden her $t' \ne t$ reddedilir.
2. Şimdi $t_1 = E_k(\texttt{42}) = \texttt{b5}$ ve $t_2 = E_k(\texttt{41}) = \texttt{aa}$'dır. $(\texttt{42}, \texttt{41} \oplus \texttt{b5}) = (\texttt{42}, \texttt{f4})$ mesajını $\texttt{aa}$ etiketiyle gönderir. Alıcı $E_k(\texttt{42}) = \texttt{b5}$ değerini, sonra $\texttt{b5} \oplus \texttt{f4} = \texttt{41}$ ve $E_k(\texttt{41}) = \texttt{aa}$ değerlerini hesaplar.
3. Saldırgan tahmin edebilir. Rastgele bir fonksiyonun yeni bir noktadaki değeri düzgün dağılır, bu yüzden tahmin edilen $\ell$ bitlik bir etiket $2^{-\ell}$ olasılıkla doğrudur. $\ell$ bitlik etiketleri olan hiçbir kod bundan kaçınamaz.
:::

::: answer chk:hmsg-carter-wegman
1. Horner kuralı önce $a = 1$, sonra $1 \cdot 345 + 1 = 346$, sonra $346 \cdot 345 + 2 = 119\,372 \equiv 149$ ve sonunda $149 \cdot 345 = 51\,405 \equiv 455$ verir. Etiket $455 + 712 = 1167 \equiv 148$'dir.
2. Uzunluk bloğu olmadan $m$ mesajı $m_1 x^s + \cdots + m_s x$ verir. Öndeki bir sıfır bloğu bu polinomu değiştirmez. Bu yüzden $(3, 141)$ ve $(0, 3, 141)$, ikisi de $3x^2 + 141x$ verir ve her anahtar altında aynı etiketi alır.
3. Uzunluk bloğuyla birlikte $l = 2^{20} + 1$'dir, bu yüzden sınır $(2^{20} + 1)/2^{64}$, yani yaklaşık $2^{-44}$'tür.
:::

::: answer chk:hmsg-collisions
1. Ortalama yaklaşık $1.25 \cdot 2^{32}$, yani $5.4 \cdot 10^9$ hesaplamadır. Bir ters görüntü yaklaşık $2^{64}$, yani $1.8 \cdot 10^{19}$ hesaplama gerektirir.
2. O zaman $t = 0$'dır, bu yüzden başlangıcın bir kuyrukta öncülü yoktur. Adım 2, $c$'nin bir $i$ katı için $y = x_i$ ile biter, bu yüzden $y = x_0$'dır. Adım 4 hemen $x = y = x_0$ ile durur ve döndürülecek bir çakışma yoktur.
3. Burada $2^{\ell} \le 2^{2 \log_2 \lambda + 1} = 2\lambda^2$'dir. $2^{\ell} + 1$ farklı kelimenin özetini alın. Güvercin yuvası ilkesi gereğince bunlardan ikisi aynı değeri alır. Bu en çok $2\lambda^2 + 1$ hesaplamaya mal olur; bu sayı polinomdur ve saldırgan 1 olasılıkla kazanır.
:::

::: answer chk:hmsg-merkle-damgard
1. İki kez. Dolgu en az $1 + 8 = 9$ bayt ekler ve $100 + 9 = 109 > 64$'tür, bu yüzden dolgulu metin 128 bayttır.
2. $I_{j+1}$'in ilk $n$ biti $z_j$, $I'_{j+1}$'in ilk $n$ biti $z'_j$'dür. Eşit girdilerin ilk bitleri eşittir.
3. Anahtar ve mesaj altı blok verir. Etiketten başlayarak $h(459, 500) = 487$, sonra $h(487, 7) = 457$ olur ve 6 uzunluk bloğu $h(457, 6) = 666$ verir.
:::

::: answer chk:hmsg-hmac-sponge
1. Saldırgan yalnızca dış özeti görür. Dış özetin uzatılması, $H$'nin $(k \oplus \mathrm{opad}) \,\|\, v \,\|\, \mathrm{pad} \,\|\, y$ üzerindeki değerini verir. Bir mesajın dış girdisi bir anahtar bloğu ve 32 bayttır, bu yüzden bu kelime hiçbir mesajın dış girdisi değildir.
2. İki kez. Oran 136 bayttır ve $200 + 1 \le 272$'dir, bu yüzden dolgulu mesaj iki blokludur. 256 bitlik çıktı oran kısmına sığar, bu yüzden sıkma başka bir çağrı gerektirmez.
3. 128 bitlik kapasitede bir iç çakışma yaklaşık $2^{64}$ çağrıya mal olur. Bu, çıktıya yapılan doğum günü saldırısının $2^{128}$ çağrısından daha ucuzdur, bu yüzden cevap yaklaşık $2^{64}$'tür.
:::

::: answer chk:hmsg-merkle-tree
1. 30 değer, yani $30 \cdot 32 = 960$ bayt.
2. $\mathtt{c}$ yaprağının indisi $2 = 010$'dır. İspat, $\mathtt{d}$ yaprağının $\mathtt{d070dc5b}\ldots$ değeri, $\mathtt{a}$ ve $\mathtt{b}$'nin üzerindeki düğümün $\mathtt{b137985f}\ldots$ değeri ve $\mathtt{e}, \ldots, \mathtt{h}$'nin üzerindeki düğümün $\mathtt{942c3c76}\ldots$ değeridir.
3. Yol üzerindeki $D + 1$ değer: yaprak değeri, atalarının değerleri ve kök.
:::

::: answer chk:hmsg-random-oracle
1. En çok $q(q-1)/2^{129} < 2^{80}/2^{129} = 2^{-49}$.
2. Rastgele bir kâhin yinelenen bir sorguya aynı cevabı verir. Saldırganın elinde eski değer vardır; yeniden sorabilir ya da eski değeri sonra kullanabilir. Değiştirilmiş bir cevabın dağılımı rastgele bir kâhininki olmazdı, bu yüzden ispat artık doğru oyun hakkında olmazdı.
3. İspat, $H$'nin iç yapısı olmamasını kullanır. SHA-256'nın bir iç yapısı vardır: bir sıkıştırma fonksiyonunun zinciridir ve @prop:hmsg-length-extension içindeki uzunluk uzatma, $\mathrm{SHA256}(k \,\|\, m)$'nin etiketlerini taklit eder.
:::

::: answer chk:hmsg-authenticated
1. İhmal edilebilir bir olasılık dışında $\bot$ döndürür, çünkü değiştirilmiş ikili yenidir ve üzerindeki geçerli bir etiket taklit olurdu. Değiştirilmiş her şifreli metin aynı $\bot$'u alır, bu yüzden saldırgan içerik hakkında hiçbir şey öğrenmez.
2. Oyun 1'de her şifre çözme sorgusu ya önceki bir şifreleme sorgusunun, $\mathcal{B}$'nin saklamış olduğu mesajını ya da $\bot$ alır. İkisi de $k_E$'yi gerektirmez.
3. İki mesaj aynı sayaç bloklarını kullanır, bu yüzden $c_1 \oplus c_2 = m_1 \oplus m_2$ olur. GHASH'in girdileri $c_i$ ve aynı uzunluklar bloğudur, bu yüzden $T_1 \oplus T_2 = (c_1 \oplus c_2) H^2$ olur. Bu $H^2$'yi verir ve karakteristiği 2 olan sonlu bir cisimde kare alma birebir örten olduğu için $H$ onun tek kareköküdür. O zaman $E_K(J_0) = T_1 \oplus S_1$ olur ve saldırgan bu nonce altında herhangi bir şifreli metni etiketleyebilir.
:::

## Alıştırmalar

::: solution exr:hmsg-poly-compute
1. $a = 1$, sonra $1 \cdot 345 + 2 = 347$, sonra $347 \cdot 345 + 3 = 119\,718 \equiv 495$, sonra uzunluk bloğu: $495 \cdot 345 + 3 = 170\,778 \equiv 605$ ve sonunda $605 \cdot 345 = 208\,725 \equiv 849$. Etiket $849 + 712 = 1561 \equiv 542$'dir.
2. $(3, 141, 0)$ için: $3$, sonra $157$, sonra $157 \cdot 345 + 0 = 54\,165 \equiv 158$, sonra $158 \cdot 345 + 3 = 54\,513 \equiv 506$ ve $506 \cdot 345 = 174\,570 \equiv 321$. Etiket $321 + 712 \equiv 14$'tür. $(0, 3, 141)$ için: $0$, sonra $3$, sonra $3 \cdot 345 + 141 = 1176 \equiv 157$, sonra $157 \cdot 345 + 3 = 54\,168 \equiv 161$ ve $161 \cdot 345 = 55\,545 \equiv 519$. Etiket $519 + 712 \equiv 212$'dir. $886$, $14$ ve $212$ etiketleri birbirinden farklıdır.
3. Uzunluk bloğu olmadan $(3, 141)$, $3x^2 + 141x$ verir; $(0, 3, 141)$ aynı polinomu verir; $(3, 141, 0)$ ise $3x^3 + 141x^2$ verir. Bu yüzden $(3, 141)$ ve $(0, 3, 141)$ her anahtar altında aynı etiketi alır. Sondaki bir sıfır bloğu polinomu değiştirir, öndeki bir sıfır bloğu değiştirmez.
:::

::: solution exr:hmsg-proof-size
1. $D = 16$'dır, bu yüzden 16 değer ve $16 \cdot 32 = 512$ bayt.
2. Kontrol $D + 1 = 17$ çağrı yapar. Ağacın $2n - 1 = 131\,071$ düğümü vardır, her biri bir çağrıdır.
3. $D = 17$ ile ispatta 17 değer ve 544 bayt vardır, kontrol 18 çağrı yapar ve ağacın $262\,143$ düğümü olur. Kayıtları iki katına çıkarmak her ispata bir değer ekler.
:::

::: solution exr:hmsg-birthday-160
1. $N = 2^{160}$ ile ortalama yaklaşık $1.2533 \cdot 2^{80} \approx 1.52 \cdot 10^{24}$ hesaplamadır; $1/2$ olasılığına ise yaklaşık $1.1774 \cdot 2^{80} \approx 1.42 \cdot 10^{24}$ hesaplamadan sonra ulaşılır.
2. $1.1774 \cdot 2^{80} / 2^{40} = 1.1774 \cdot 2^{40} \approx 1.29 \cdot 10^{12}$ saniye, yani yaklaşık $41\,000$ yıl. Ortalama için yaklaşık $44\,000$ yıl.
3. $1.2533 \cdot 2^{80} / 2^{63.1} = 1.2533 \cdot 2^{16.9} \approx 1.5 \cdot 10^5$. Bu, Kısım 4.5'teki 100 000'den büyük çarpanla uyuşur.
:::

::: solution exr:hmsg-cbc-fails
1. Tek bir $m$ bloğunun $t = E_k(m)$ etiketini sorun. $(m, m \oplus t)$ mesajının etiketi $t$'dir: zincir $E_k(m) = t$, sonra $E_k(t \oplus m \oplus t) = E_k(m) = t$'dir. Mesaj iki blokludur, bu yüzden yenidir.
2. $(m_1, \ldots, m_s, m'_1 \oplus t, m'_2, \ldots, m'_r)$ mesajını $t'$ etiketiyle gönderin. $s$ bloktan sonra zincir değeri $t$'dir. Sonraki adım, $m'$'nün zincirinin ilk adımı olan $E_k(t \oplus m'_1 \oplus t) = E_k(m'_1)$'dir ve oradan sonra zincir $t'$'ye kadar $m'$'yü izler. Mesaj iki sorgudan da uzundur, bu yüzden yenidir.
3. $m_1 \ne m_2$ olmak üzere $(m_1)$'in etiketi $t_1$'i ve $(m_2)$'nin etiketi $t_2$'yi sorun. $(m_1, \langle 1 \rangle)$'in zinciri $E_k(m_1)$, sonra $t_1$'dir. Sonra herhangi bir $w$ bloğu için $(m_1, \langle 1 \rangle, w)$'nun etiketi $t_3$'ü sorun. Zinciri iki adımdan sonra $t_1$'den, sonra $z_3 = E_k(t_1 \oplus w)$'dan geçer ve $t_3 = E_k(z_3 \oplus \langle 3 \rangle)$ olur. Şimdi $(m_2, \langle 1 \rangle, w \oplus t_1 \oplus t_2)$ mesajını $t_3$ etiketiyle taklit edin. Zinciri iki adımdan sonra $t_2$'den, sonra $E_k(t_2 \oplus w \oplus t_1 \oplus t_2) = z_3$'ten geçer ve 3 uzunluk bloğu $t_3$ verir. İlk bloğu $m_2 \ne m_1$'dir, bu yüzden bu mesaj sorulmamıştır.
:::

::: solution exr:hmsg-nonce-reuse
$t = P_m(k) + r$ ve $t' = P_{m'}(k) + r$ olduğu için $D(k) = (t - r) - (t' - r) - (t - t') = 0$ olur. Kısım 4.2, $P_m - P_{m'} - \delta$'nın her $\delta$ için, burada $\delta = t - t'$ için, sıfırdan farklı bir polinom olduğunu gösterdi. İki mesaj da en çok $l - 1$ blokludur, bu yüzden $D$'nin derecesi en çok $l$'dir.

$R$, $D$'nin köklerinin kümesi olsun. $k$'yi içerir ve @prop:idom-roots gereğince en çok $l$ elemanı vardır. Saldırgan $R$'yi hesaplar, düzgün dağılımla bir $x \in R$ seçer ve $r_x = t - P_m(x)$ maskesini alır. Yeni bir $m^*$ mesajı için $P_{m^*}(x) + r_x$ etiketini verir. $x = k$ ise $r_x = r$'dir ve etiket doğrudur.

Saldırgan $x$'i $R$'den kendi madenî paralarıyla çeker, bu yüzden $R$ sabitlendikten sonra $x$, $k$'den bağımsızdır. $k$'nin $R$ üzerindeki dağılımı ne olursa olsun, $x = k$ olması olasılığı $1/\lvert R \rvert \ge 1/l$'dir. Olası $R$ kümeleri üzerinden alınan ortalama sınırı korur.
:::

::: solution exr:hmsg-length-extension
1. $t$'yi, yüksek bayt başta olmak üzere 32 bitlik sekiz kelime olarak okuyun; bu, dolgulu $x \,\|\, \mathrm{Pad}(n)$ metninden sonraki zincir değeridir. Bu dolgulu metin $n' = n + \lvert \mathrm{Pad}(n) \rvert$ bayttır, bu da 64'ün bir katıdır. Yeni metin $n' + \lvert y \rvert$ bayttır, bu yüzden geri kalanı $y \,\|\, \mathrm{Pad}(n' + \lvert y \rvert)$'dir. Geri kalanın 64 baytlık her bloğunda `Compress` çağırın ve sekiz kelimeyi yeniden yazın. Bu, SHA-256'nın dolgusuyla @prop:hmsg-length-extension önermesinin ispatıdır.
2. Burada $x$ 26 bayttır, bu yüzden $\mathrm{Pad}(26)$ 38 bayttır: $\texttt{80}$, sonra 29 sıfır baytı, sonra bit cinsinden 208 uzunluğu $\texttt{00} \ldots \texttt{00}\,\texttt{d0}$ olarak. $x$'in özeti $\texttt{0879875e}$ ile başlar. Fonksiyon ve 76 baytlık $x \,\|\, \mathrm{Pad}(26) \,\|\, y$'nin `Sum256` değeri, ikisi de şunu verir:
$$ \mathtt{896638dc\ 2785a006\ a199a441\ 60850282\ 7ca98900\ 9a0877db\ 1879a2fb\ 308ed574} . $$
Geri kalan tek bloktur, bu yüzden fonksiyon `Compress`'i bir kez çağırır.
3. Fonksiyon, sonraki adımın başlangıcı olarak sekiz kelimelik zincir değerinin tamamını gerektirir. SHA-512/256 zincir değerinin yalnızca yarısını verir. Bir uzatma diğer 256 biti tahmin etmek zorundadır.
:::

::: solution exr:hmsg-mac-then-encrypt
1. Dolgu kâhini saldırısı $r \,\|\, c$ şifreli metinlerini gönderir ve yalnızca dolgunun doğru olup olmadığını bilmesi gerekir. Yanlış bir dolgu birinci hatayı, doğru bir dolgu ikinci hatayı verir, çünkü o zaman etiket neredeyse kesinlikle yanlıştır. Demek ki alıcı bir dolgu kâhinidir ve Bölüm 3'teki saldırı her bloğun şifresini çözer. Etiket onu durdurmaz, çünkü şifrelenmiş metnin içindedir ve alıcı etikete bakmadan önce dolguya bakar.
2. Cevabın süresini. Doğru bir dolgu, etiketin fazladan bir hesaplamasına mal olur, bu yüzden süre, hata mesajının gizlediği biti gösterir.
3. Orada alıcı önce şifreli metnin üzerindeki etiketi kontrol eder. Değiştirilmiş bir şifreli metin, ihmal edilebilir bir olasılık dışında, hiçbir şifre çözülmeden $\bot$ alır. Alıcı böyle bir şifreli metnin hiçbir dolgusuna bakmaz, bu yüzden ne cevap ne de süresi içeriğe bağlıdır.
:::

::: solution exr:hmsg-half-input
1. $x \ne x'$ ile $H'^s(x) = H'^s(x')$ olduğunu varsayalım. Son $\ell$ bit aynıdır, bu yüzden $H^s(x) = H^s(x')$ olur; bu, $H^s$'nin bir çakışmasıdır. $H$'ye karşı saldırgan, $H'$'ye karşı bir saldırganı aynı $s$ üzerinde çalıştırır ve onun ikilisini verir. O saldırgan her kazandığında o da kazanır.
2. Aynı biçimde, $G^s(x) = G^s(x')$ eşitliği $x \ne x'$ için $H^s(x) = H^s(x')$ verir.
3. Anahtar $x$'in ilk yarısını, yani $2\ell$ bitinin $\ell$ tanesini gösterir. Çakışma direnci girdi çiftlerinin bir özelliğidir. Değerin tek bir girdi hakkında ne gösterdiği konusunda hiçbir şey söylemez; bir anahtar ise başka bir özellik gerektirir, örneğin Kısım 4.7'deki rastgele kâhin modelinin özelliğini.
:::

::: solution exr:hmsg-strong
1. $\mathcal{A}'$ yeni koda karşı bir taklitçi olsun. Eski koda karşı $\mathcal{A}$ taklitçisi $\mathcal{A}'$'yü çalıştırır. Her $m$ sorgusu için kendi kâhinine $t = \mathrm{Mac}_k(m)$'yi sorar, düzgün dağılımlı bir $\beta$ biti çeker ve $t \,\|\, \beta$ cevabını verir. Bu, gerçek oyunun dağılımıdır. $\mathcal{A}'$ yeni bir $m^*$ mesajıyla $(m^*, t^* \,\|\, \beta^*)$ verdiğinde $\mathcal{A}$, $(m^*, t^*)$ verir. Mesaj $\mathcal{A}$ için de yenidir ve $\mathrm{Vrfy}'$, ancak ve ancak $\mathrm{Vrfy}_k(m^*, t^*) = 1$ ise kabul eder. Demek ki $\mathcal{A}'$ her kazandığında $\mathcal{A}$ da kazanır.
2. Bir $m$ mesajının $t \,\|\, \beta$ etiketini sorun ve $(m, t \,\|\, (1 - \beta))$ verin. Doğrulama bunu kabul eder ve bu ikili $Q$ içinde değildir. Taklitçi güçlü oyunu 1 olasılıkla kazanır.
:::

::: solution exr:hmsg-encrypt-and-mac
1. Şifreleme kâhinine $m_0$'ı sorun ve onunla birlikte $t = \mathrm{Mac}_{k_M}(m_0)$ etiketini alın. $m_1 \ne m_0$ olan $(m_0, m_1)$ ikilisini gönderin ve meydan okumayla birlikte bir $t^*$ etiketi alın. $t^* = t$ ise $b' = 0$, aksi hâlde $b' = 1$ cevabını verin. $b = 0$ için, kod deterministik olduğundan $t^* = t$'dir ve cevap doğrudur. $b = 1$ için, $\mathrm{Mac}_{k_M}(m_1) = \mathrm{Mac}_{k_M}(m_0)$ olmadıkça cevap doğrudur. $\varepsilon$ bu olayın olasılığı olsun. $m_0$'ın etiketini soran ve onu $m_1$'in etiketi olarak veren bir taklitçi $\varepsilon$ olasılıkla kazanır, bu yüzden $\varepsilon$ ihmal edilebilirdir. O zaman $\Pr[b' = b] = 1 - \varepsilon/2$ ve avantaj $\frac12 - \varepsilon/2$ olur.
2. $\mathrm{Mac}'$'ye karşı bir $\mathcal{A}'$ taklitçisi, $\mathrm{Mac}$'e karşı bir $\mathcal{A}$ taklitçisi verir. $\mathcal{A}$ her $m$ sorgusunu $b \,\|\, \mathrm{Mac}_k(m)$ ile cevaplar; burada $b$, $m$'nin kendisinden gelir. $\mathcal{A}'$ bir $(m^*, b^* \,\|\, t^*)$ verdiğinde $\mathcal{A}$, $(m^*, t^*)$ verir. Birincisi geçerliyse ikincisi de geçerlidir. Bu kodla şifrele ve etiketle yöntemi, şifre ne yaparsa yapsın, her mesajın ilk bitini açık olarak gösterir.
:::

::: solution exr:hmsg-compute
`FirstCollision32`, ortak değeri $\texttt{c11eb5e6}$ olan $69\,235$ ve $95\,303$ sayılarını döndürür. `69235` metninin SHA-256 değeri `c11eb5e648603242` ile, `95303` metninin SHA-256 değeri `c11eb5e6b0d967bb` ile başlar. $95\,303$ geldiğinde tabloda $0, \ldots, 95\,302$'nin $95\,303$ değeri vardır, bu yüzden arama $95\,304$ hesaplama yapmıştır. Ortalama yaklaşık $82\,138$'dir. @eq:hmsg-birthday gereğince bir arama yaklaşık $e^{-95\,304 \cdot 95\,303 / 2^{33}} \approx e^{-1.06} \approx 0.35$ olasılıkla $95\,304$ denemeyi geçer, demek ki bu arama biraz şanssızdı.
:::

::: solution exr:hmsg-lean
```lean
example (f : (Fin 9 → Bool) → (Fin 8 → Bool)) :
    ∃ x y, x ≠ y ∧ f x = f y :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)
```
Lemma, daha çok elemanlı sonlu bir tipten daha az elemanlı sonlu bir tipe giden bir dönüşümün bir değeri iki kez aldığını söyler. Eleman sayılarının eşitsizliğini, burada $2^8 < 2^9$'u gerektirir. `simp` taktiği iki sayıyı `Fintype.card_fun`, `Fintype.card_bool` ve `Fintype.card_fin` ile hesaplar ve sonra $256 < 512$'yi kontrol eder. Başka kelime uzunlukları için yalnızca bu eşitsizlik değişir.
:::

::: solution exr:hmsg-suffix-free
1. $x \ne x'$ ve $H^s(x) = H^s(x')$ olsun. $B \le B'$ olmak üzere $x_1, \ldots, x_B$, $\mathrm{pad}(x)$'in blokları, $x'_1, \ldots, x'_{B'}$ ise $\mathrm{pad}(x')$'nün blokları olsun; zincirler ile $I_i$ ve $I'_i$ girdileri @thm:hmsg-merkle-damgard ispatındaki gibi olsun. Girdileri sondan karşılaştırın: $a = 0, \ldots, B - 1$ için $I_{B-a}$'yı $I'_{B'-a}$ ile. $\mathrm{pad}(x)$, $\mathrm{pad}(x')$'nün son parçası olmadığı için $x_{B-a}$ ve $x'_{B'-a}$ blokları en az bir $a$ için farklıdır, bu yüzden en az bir girdi çifti farklıdır. $a$ böyle en küçük indis olsun. $a = 0$ ise $h^s(I_B) = H^s(x) = H^s(x') = h^s(I'_{B'})$ olur. $a > 0$ ise $I_{B-a+1} = I'_{B'-a+1}$'dir ve bunların ilk $n$ biti $h^s(I_{B-a}) = h^s(I'_{B'-a})$ verir. İki durumda da, en çok $B + B'$ hesaplamayla, $h^s$'nin bir çakışmasını elde ederiz.
2. $x$ ve $x'$ sırasıyla $L$ ve $L'$ bitlik olsun. $L \ne L'$ ise son blokların son 64 biti farklıdır, bu yüzden son bloklar farklıdır ve dolgulu kelimelerden hiçbiri diğerinin son parçası değildir. $L = L'$ ise dolgulu kelimelerin uzunluğu aynıdır, bu yüzden bir son parça kelimenin tamamı olurdu. Ama $x \ne x'$, $\mathrm{pad}(x) \ne \mathrm{pad}(x')$ verir.
3. Herhangi bir $x$ girdisi için $u \,\|\, x$'in dolgulu kelimesi $u \,\|\, \mathrm{pad}(x)$'tir, bu yüzden $\mathrm{pad}(x)$ bir son parçadır. $h^s(\mathrm{IV} \,\|\, u) = \mathrm{IV}$ ise $u \,\|\, x$'in zinciri bir adımdan sonra $\mathrm{IV}$'ye geri döner ve sonra $x$'in zincirini izler. Bu yüzden $H^s(u \,\|\, x) = H^s(x)$ olur ve bu ikiliden $h^s$'nin hiçbir çakışması çıkmaz: $u$ bir çakışma değil, bir sabit noktadır.
:::

::: solution exr:hmsg-multicollision
1. Sabit üç $a < b < c$ indisi için $y_a = y_b = y_c$ olayının olasılığı $1/N^2$'dir: $y_a$ verildiğinde $y_b$ ve $y_c$'nin her biri ona $1/N$ olasılıkla rastlar. $\binom{n}{3}$ üçlü üzerinden birleşim sınırı iddiayı verir.
2. Eşit üçlülerin sayısının beklenen değeri $\binom{n}{3}/N^2$'dir, bu da yaklaşık $n^3/(6N^2)$'dir. $n \approx (6 \cdot 2^{64})^{1/3} \approx 1.82 \cdot 2^{21.33} \approx 4.8 \cdot 10^6$ için 1'dir. 32 bite yapılan doğum günü saldırısı ortalama yaklaşık $82\,000$ deneme gerektirir, bu da yaklaşık 58'de biridir.
3. Sabit $r$ indis için eşit değerlerin olasılığı $1/N^{r-1}$'dir ve $\binom{n}{r} \le n^r / r!$ indis kümesi vardır. Bu yüzden olasılık en çok $n^r / (r!\, N^{r-1})$'dir. $n$, $(r!)^{1/r} N^{(r-1)/r}$ yakınında olmadıkça bu küçüktür. $N = 2^{\ell}$ için bu, yalnızca $r$'ye bağlı bir çarpan dışında, yaklaşık $2^{(r-1)\ell/r}$ hesaplamadır.
:::

::: solution exr:hmsg-tree-domains
1. $u_0 = \mathtt{00} \,\|\, d$ ve $u_1, \ldots, u_{D'}$ kontrolün girdileri olsun; demek ki $H^s(u_{D'}) = r$'dir. Dürüst ağaçta kökten aşağı yürüyün. $a$ adımında, kökten başlayarak, $D - a$ düzeyindeki dürüst $N_a$ düğümünü alın. $N_{a+1}$, onun $i$'nin $D' - 1 - a$ numaralı bitinin verdiği taraftaki çocuğu olsun. $u_{D'-a}$'yı $N_a$'nın $U_a$ girdisiyle karşılaştırın. $a = 0$ için ikisinin de özeti $r$'dir. $u_{D'-a} = U_a$ ise seçilen taraftaki çocuk değerleri aynıdır, bu yüzden $H^s(u_{D'-a-1})$, $N_{a+1}$'in değeridir, yani $H^s(U_{a+1})$'dir. Demek ki her adımda iki girdinin değeri aynıdır. Bir adımda farklılarsa bir çakışmamız vardır. Aksi hâlde yollardan biri bitene kadar devam edin. $D' < D$ ise $a = D'$ olduğunda kontrolün girdisi $u_0 = \mathtt{00} \,\|\, d$'dir, $N_{D'}$ ise girdisi $\mathtt{01}$ ile başlayan bir iç düğümdür. $D' > D$ ise $a = D$ olduğunda $N_D$ düğümü, girdisi $\mathtt{00}$ ile başlayan bir yapraktır, kontrolün $u_{D'-D}$ girdisi ise $\mathtt{01}$ ile başlar. İki durumda da girdiler farklıdır ve değerleri aynıdır.
2. Baytlar olmadan, çocuk değerleri $L$ ve $R$ olan 1. düzeydeki bir düğümü ve $d = L \,\|\, R$ kelimesini alın. O zaman $H(d)$ bu düğümün değeridir. Köke kadar ispatında $D - 1$ değer vardır ve düğümün indisiyle yapılan kontrol $d$'yi kabul eder. Bu kontrolün her girdisi dürüst bir düğümün girdisidir, bu yüzden aynı değeri alan iki farklı girdi ortaya çıkmaz ve bundan bir çakışma çıkmaz.
3. Baytlar, yaprakların özeti olan $x \mapsto H(\mathtt{00} \,\|\, x)$ ile iç düğümlerin özeti olan $x \mapsto H(\mathtt{01} \,\|\, x)$'i birbirinden ayrı tutar. @pit:hmsg-domains içindeki gibi, girdileri hiç karşılaşmaz.
:::

::: solution exr:hmsg-hash-then-prf
1. $\mathcal{A}$, $m_1, \ldots, m_q$'nun etiketlerini sorsun ve yeni bir $m^*$ mesajıyla $(m^*, t^*)$ versin. $C$, bir $i$ için $H^s(m^*) = H^s(m_i)$ olması olayı olsun. Çakışma bulucu $s$'yi alır, $k$'yi kendisi çeker, $\mathcal{A}$'yı çalıştırır ve her sorguyu $F_k(H^s(m_i))$ ile cevaplar. $C$ gerçekleşirse $m^*$ ve $m_i$'yi verir. $m^*$ yeni olduğu için bunlar farklıdır. Bu yüzden $\Pr[C]$ en çok bu bulucunun avantajıdır. $\ell$ bitlik girdiler üzerindeki $F_k$ koduna karşı $\mathcal{B}$ taklitçisi $s$'yi kendisi çeker ve $\mathcal{A}$'yı çalıştırır. $m_i$ sorgusunu, kendi kâhinine $y_i = H^s(m_i)$'nin etiketini sorarak cevaplar. Sonunda $(H^s(m^*), t^*)$ verir. $\mathcal{A}$ kazanırsa ve $C$ gerçekleşmezse $H^s(m^*)$, $y_i$'ler arasında değildir ve $t^* = F_k(H^s(m^*))$'dır, bu yüzden $\mathcal{B}$ kazanır.
2. $\mathcal{B}$ için @thm:hmsg-prf-mac gereğince, en çok $q + 1$ sorgu yapan öyle bir $\mathcal{D}$ ayırt edicisi vardır ki şu sağlanır:
$$ \Pr[\mathcal{A} \text{ kazanır}] \le \Pr[C] + \mathrm{Adv}^{\mathrm{prf}}_F(\mathcal{D}) + 2^{-\ell'} . $$
3. $m$'nin $t$ etiketini sorun ve $(m', t)$ verin. $H^s(m') = H^s(m)$ olduğu için geçerlidir. $s$ anahtarı herkese açıktır, bu yüzden saldırgan çakışmayı herhangi bir sorgudan önce arayabilir. HMAC'te iç zincir gizli $\kappa_2$ değerinden başlar, bu yüzden saldırgan çevrimdışı arama yapamaz: $F_{\kappa_2}$ hakkında yalnızca etiketler aracılığıyla bir şey öğrenir. Zayıf biçimin orada yetmesinin nedeni budur.
:::

::: solution exr:hmsg-joux
1. $z_0 = \mathrm{IV}$ olsun. $i = 1, \ldots, r$ için, $u \mapsto h(z_{i-1} \,\|\, u)$'ya yapılan doğum günü saldırısı, aynı $z_i$ değerini alan iki $b_i \ne b'_i$ bloğu verir. Her yerde $b_i$ ya da $b'_i$'nün her seçimi, $r$ adımdan sonraki zincir değeri $z_r$ olan $r$ blokluk bir metin verir. $2^r$ metnin hepsinin uzunluğu, dolayısıyla uzunluk bloğu ve $H$ değeri aynıdır. $h$ rastgele bir fonksiyon gibi davranıyorsa bu yaklaşık $r \cdot 1.25 \cdot 2^{n/2}$ hesaplama gerektirir.
2. $r$'yi $n'/2$'nin biraz üzerinde, örneğin $r = n'/2 + 1$ alın ve 1. maddedeki maliyetle, $H$ değeri aynı olan $2^r$ metin kurun. $G$'yi hepsinde hesaplayın. Bunlar $n'$ bitlik $2 \cdot 2^{n'/2}$ değerdir, bu yüzden $G$ rastgele bir fonksiyon gibi davranıyorsa @eq:hmsg-birthday gereğince ikisi yaklaşık $1 - e^{-2} \approx 0.86$ olasılıkla aynıdır. Böyle bir ikilinin hem $H$ hem $G$ değeri aynıdır, bu yüzden $K$'nin bir çakışmasıdır. Maliyet, küçük çarpanlar dışında, yaklaşık $(n'/2) \cdot 2^{n/2} + 2^{n'/2}$ hesaplamadır. $n = n' = 256$ için bu yaklaşık $2^{135}$'tir; 512 bite yapılan doğum günü saldırısı için ise $2^{256}$'dır. Demek ki $K$, $H$ ve $G$'den güçlü olanından yalnızca biraz daha güçlüdür.
:::

::: solution exr:hmsg-cgh
1. Sabit bir $P$ programı için $P(1), \ldots, P(t)$ değerleri sabit kelimelerdir ve zamanında durmayan bir program kontrolü geçemez. $H(1), \ldots, H(t)$ değerleri bağımsızdır ve $\ell$ bit üzerinde düzgün dağılır, bu yüzden $t$ değerin hepsi $2^{-\ell t}$ olasılıkla uyuşur. $L = \lvert m \rvert$ olsun; demek ki $t = L + \lambda$'dır. En çok $L$ bitlik $2^{L+1}$'den az program vardır. Bu yüzden en çok $L$ bitlik programlardan en az birinin kontrolü geçmesi olasılığı en çok $2^{L + 1 - \ell(L + \lambda)} \le 2^{1 - \lambda - (\ell - 1)L}$'dir. $\ell \ge 2$ için bütün $L \ge 0$ üzerinden toplam en çok $2^{2 - \lambda}$'dır. Bu olay yalnızca $H$'ye bağlıdır. Onun dışında yeni imzalayan eskisi gibi davranır, bu yüzden @lem:secd-difference gereğince her saldırganın başarısı en çok $2^{2-\lambda}$ kadar değişir.
2. Saldırgan, içinde $s$ de bulunan $H^s$ programını yazar ve bu metin için bir imza ister. Adım sayısının sınırı $H^s$'nin $t$ kısa girdideki süresini karşılıyorsa kontrol başarılı olur ve imzalayan gizli anahtarını verir. O zaman saldırgan herhangi bir mesajı imzalar.
3. Yeni şema başarısız olmak üzere kurulmuştur: kullanımdaki hiçbir şema mesajlarını program olarak çalıştırmaz. Örnek yalnızca, rastgele kâhin modelindeki bir ispatın, kâhinin yerini alan her fonksiyon için bir ispat olmadığını gösterir.
:::
