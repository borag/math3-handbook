---
title: Bir anahtarı paketlemek
source: content/C9-cryptography/05-rsa-encryption/02-rsac-hybrid.md
source_hash: "1e368b2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açık anahtarlı bir işlem, binlerce bitlik bir sayı modülünde bir kuvvete mal olur ve RSA'nın bir şifreli metni, mesaj ne olursa olsun, $N$ büyüklüğündedir. Bölüm 3'ün simetrik bir şifresi çok daha hızlıdır ve yalnızca birkaç bayt ekler. Bu yüzden gerçek sistemler açık anahtarı yalnızca yeni bir simetrik anahtar göndermek için kullanır ve @fig:rsac-hybrid ile gösterildiği gibi mesajı simetrik şifre taşır. Bu kısım birinci yarıyı tanımlar ve her iki yarı güvenli olduğunda ikilinin güvenli olduğunu ispatlar.

## Anahtar kapsülleme

Açık anahtarlı yarının, seçilen bir mesajı şifrelemesi gerekmez. Rastgele bir anahtar ile onu taşımanın bir yolunu birlikte üretmesi yeter.

::: definition def:rsac-kem (Anahtar kapsülleme mekanizması)
Anahtarlarının uzunluğu $\ell(\lambda)$ olan bir **anahtar kapsülleme mekanizması** (key encapsulation mechanism), verimli algoritmalardan oluşan bir üçlüdür.

- $\mathrm{Gen}(1^\lambda)$ bir $(pk, sk)$ ikilisi verir.
- $\mathrm{Encaps}(pk)$ rastgele seçimler yapar ve bir $(c, k)$ ikilisi verir; burada $k \in \{0,1\}^{\ell(\lambda)}$ anahtar, $c$ ise onun kapsülüdür.
- $\mathrm{Decaps}(sk, c)$ bir anahtar ya da $\bot$ işaretini verir.

$\mathrm{Gen}$'den gelen her $(pk, sk)$ ve $\mathrm{Encaps}(pk)$'nin her $(c, k)$ çıktısı için $\mathrm{Decaps}(sk, c) = k$ ise mekanizma doğrudur. Seçilmiş şifreli metinli oyunda $\mathcal{C}$, $(pk, sk) \leftarrow \mathrm{Gen}(1^\lambda)$, $(c^*, k_0) \leftarrow \mathrm{Encaps}(pk)$, düzgün dağılımlı bir $k_1 \in \{0,1\}^{\ell(\lambda)}$ ve bir $\beta$ biti çeker. Sonra $\mathcal{A}$, $pk$, $c^*$ ve $k_\beta$'yı alır. Herhangi bir $c \ne c^*$ gönderip $\mathrm{Decaps}(sk, c)$ alabilir. Sonunda bir $\beta'$ biti verir. $\mathrm{Adv}_{KEM}(\mathcal{A}) = |\Pr[\beta' = \beta] - 1/2|$ avantajı her verimli $\mathcal{A}$ için ihmal edilebilirse mekanizma CCA güvenlidir. Sorgular olmadan oyun, CPA güvenliğini tanımlar.
:::

Demek ki anahtar, kapsülünün ve diğer bütün kapsüllere verilen cevapların yanında bile düzgün dağılımlı görünmelidir. $\ell$ bitlik mesajlar için açık anahtarlı bir şema hemen bir mekanizma verir: $k$ çekin ve onu şifreleyin. @sec:rsac-padding, rastgele bir $x$ için $c = x^e \bmod N$ ve $x$'ten türetilen bir anahtarla, doğrudan RSA'dan bir mekanizma kurar.

## Hibrit şema

$(\mathrm{Gen}_K, \mathrm{Encaps}, \mathrm{Decaps})$, anahtarlarının uzunluğu $\ell$ olan bir mekanizma, $(\mathrm{Enc}_S, \mathrm{Dec}_S)$ ise anahtarları $\ell$ uzunlukta düzgün dağılımlı kelimeler olan, Bölüm 3'ten bir şifre olsun. **Hibrit şifreleme** (hybrid encryption) onları açık anahtarlı bir şemada birleştirir.

- $\mathrm{Gen} = \mathrm{Gen}_K$.
- $\mathrm{Enc}(pk, m)$: $(c_1, k) \leftarrow \mathrm{Encaps}(pk)$ ve $c_2 \leftarrow \mathrm{Enc}_S(k, m)$ olsun. $(c_1, c_2)$ verin.
- $\mathrm{Dec}(sk, (c_1, c_2))$: $k = \mathrm{Decaps}(sk, c_1)$ olsun. $k = \bot$ ise $\bot$, aksi hâlde $\mathrm{Dec}_S(k, c_2)$ verin.

Doğruluk, iki parçanın doğruluğundan çıkar. Her mesaj yeni bir anahtar alır, bu yüzden şifrenin yalnızca tek bir meydan okumaya dayanması gerekir. Seçilmiş şifreli metinler altındaki güvenliği, saldırganın şifreleme de isteyebildiği @def:symc-cca güvenliğidir, ama aşağıdaki ispat yalnızca şifre çözme ister.

::: theorem thm:rsac-hybrid (Hibrit şema CCA güvenlidir)
Hibrit şemaya seçilmiş şifreli metinlerle (@def:rsac-pke-security) karşı oynayan her $\mathcal{A}$ saldırganı için, mekanizmaya karşı bir $\mathcal{B}_1$ ve şifreye karşı bir $\mathcal{B}_2$ saldırganı vardır ve aşağıdaki sınır geçerlidir. Çalışma süreleri yaklaşık $\mathcal{A}$'nınki kadardır, en çok onun kadar şifre çözme sorgusu yaparlar ve
$$ \mathrm{Adv}(\mathcal{A}) \le 2\,\mathrm{Adv}_{KEM}(\mathcal{B}_1) + \mathrm{Adv}_{S}(\mathcal{B}_2) . $$ {#eq:rsac-hybrid-bound}
Demek ki mekanizma ve şifre CCA güvenliyse hibrit şema da öyledir ve @prop:rsac-one-message gereğince birçok meydan okuma için de öyle kalır.
:::

::: proof
@def:rsac-pke-security oyununda tek bir meydan okuma vardır. Oyun 0, hibrit şema için bu oyun olsun. Orada $\mathcal{C}$, $(c_1^*, k^*) \leftarrow \mathrm{Encaps}(pk)$'yi oyunun başında çeker, bu oyunu değiştirmez, ve meydan okumayı $c_2^* \leftarrow \mathrm{Enc}_S(k^*, m_b)$ olarak yapar. Bir $(c_1, c_2) \ne (c_1^*, c_2^*)$ sorgusu $\mathrm{Dec}_S(\mathrm{Decaps}(sk, c_1), c_2)$ ya da $\bot$ alır. $c_1 = c_1^*$ ise doğruluk gereğince $\mathrm{Decaps}(sk, c_1^*) = k^*$'dır. Oyun 1 aynıdır, yalnızca hem $c_2^*$ içinde hem de $c_1 = c_1^*$ olan sorguların cevaplarında $k^*$'ın yerini düzgün dağılımlı bir $k'$ anahtarı alır. $P_j$, Oyun $j$'de $b' = b$ olması olasılığı olsun.

$\mathcal{B}_1$ saldırganı $pk$, $c^*$ ve $k_\beta$'yı alır. $b$'yi çeker, $\mathcal{A}$'yı $pk$ ile çalıştırır ve $m_0, m_1$ gönderildiğinde $(c^*, \mathrm{Enc}_S(k_\beta, m_b))$ meydan okumasını verir. $c_1 \ne c^*$ olan bir $(c_1, c_2)$ sorgusu kendi kâhinine gider, kâhin $\mathrm{Decaps}(sk, c_1)$ döndürür ve $\mathcal{B}_1$ şifre çözmeyi tamamlar. $c_1 = c^*$ olan bir sorgunun şifresi $k_\beta$ ile çözülür. $\beta = 0$ ise bu Oyun 0'dır, $\beta = 1$ ise Oyun 1'dir. $\mathcal{B}_1$, $b' = b$ ise $\beta' = 0$, aksi hâlde $\beta' = 1$ verir. O zaman $\Pr[\beta' = \beta] = \frac12 P_0 + \frac12 (1 - P_1)$ olur, bu yüzden $|P_0 - P_1| = 2\,\mathrm{Adv}_{KEM}(\mathcal{B}_1)$'dir.

$\mathcal{B}_2$ saldırganı, @def:symc-cca oyununu bilmediği bir $k'$ anahtarı altında oynar. $\mathrm{Gen}_K$'yi kendisi çalıştırır, $(c_1^*, k^*) \leftarrow \mathrm{Encaps}(pk)$'yi başlangıçta, $\mathcal{A}$ bir şey sormadan önce hesaplar ve $k^*$'ı kullanmaz. Sonra $pk$'yi $\mathcal{A}$'ya verir. $m_0, m_1$'i kendi meydan okuyanına iletir, $c_2^*$'ı alır ve $\mathcal{A}$'ya $(c_1^*, c_2^*)$ verir. $c_1 \ne c_1^*$ olan bir sorguyu $sk$ ile cevaplar. Bir $(c_1^*, c_2)$ sorgusu meydan okumadan önce ya da sonra gelebilir ve @def:symc-cca şifre çözme sorgularına her an izin verir. Meydan okumadan sonra bu sorguda $c_2 \ne c_2^*$'dır. Demek ki $\mathcal{B}_2$, $c_2$'yi $k'$ kullanan kendi şifre çözme kâhinine gönderebilir. Bu, $b$ olarak $\mathcal{B}_2$'nin meydan okuyanının bitiyle Oyun 1'dir. Bu yüzden $\mathcal{B}_2$, $b'$ verir ve $|P_1 - \frac12| = \mathrm{Adv}_S(\mathcal{B}_2)$ olur.

Son olarak $\mathrm{Adv}(\mathcal{A}) = |P_0 - \frac12| \le |P_0 - P_1| + |P_1 - \frac12|$ olur, bu da @eq:rsac-hybrid-bound sınırıdır.
:::

Şifre çözme sorguları olmadan aynı ispat, CPA güvenli bir mekanizma ile tek mesaj için güvenli bir şifrenin CPA güvenli bir şema verdiğini gösterir.

::: example ex:rsac-hybrid-sizes (İki yarının maliyeti)
2048 bitlik bir modülle bir kapsülleme, $N$ modülünde bir kuvvettir ve $c_1$ 2048 bitliktir. O zaman $2^{20}$ baytlık bir mesaj bir kuvvete ve simetrik şifrenin işine mal olur; şifreli metin $c_2$'den 256 bayt daha uzundur. Aynı mesajı RSA altında 256 bayttan kısa parçalar hâlinde şifrelemek $2^{20}/256 = 4096$'dan fazla kuvvet gerektirirdi.
:::

::: pitfall pit:rsac-hybrid-weak-part (Zayıf bir yarı ikiliyi kırar)
@thm:rsac-hybrid, iki yarının da CCA güvenli olmasını gerektirir. CCA güvenli bir mekanizma ama sayaç kipinde bir şifreyle bir saldırgan $c_2^*$'ın bitlerini çevirir, $(c_1^*, c_2)$'nin şifresinin çözülmesini ister ve değiştirilmiş bitleriyle $m_b$'yi okur (@prop:symc-malleable). $(c_1^*, c_2) \ne (c_1^*, c_2^*)$ olduğu için sorguya izin verilir.
:::

::: check chk:rsac-hybrid
1. Hibrit şemada aynı mesaj aynı $pk$ altında iki kez şifrelenirse şifreli metnin hangi parçası değişir?
2. İspatta $\mathcal{A}$, $(c_1^*, c_2)$'yi sorduğunda $\mathcal{B}_2$ neden $c_2$'yi kendi kâhinine gönderebilir?
3. $\mathrm{Adv}_{KEM}(\mathcal{B}_1) \le 2^{-60}$ ve $\mathrm{Adv}_S(\mathcal{B}_2) \le 2^{-60}$ olduğunu varsayalım. @eq:rsac-hybrid-bound, $\mathrm{Adv}(\mathcal{A})$ için hangi sınırı verir?
:::
