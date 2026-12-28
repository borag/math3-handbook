---
title: Eliptik eğri kriptografisi
source: content/C9-cryptography/07-elliptic-curves/index.md
source_hash: "0b445691"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T4, sonlu bir cisim üzerindeki bir eliptik eğrinin noktalarının grubunu kurdu ve onu Diffie ve Hellman'ın değişimi ile imzalar için kullandı. 256 bitlik bir eğri, 3072 bitlik bir RSA modülüyle yaklaşık aynı güvenliği verir, bu yüzden anahtarlar ve mesajlar kısadır. Ama kâğıt üzerindeki bir grup işlemi henüz güvenli bir program değildir. İstisnası olan bir formül süreyi sızdırır, eğri üzerinde olmayan bir nokta anahtarı sızdırır ve bazı eğrilerin, ayrık logaritmalarını kolay bir probleme dönüştüren gizli bir yapısı vardır. Bu bölüm bu tehlikeleri ve yardımcı olan yapıyı, yani eşleşmeyi konu alır; eşleşme, üç taraf arasında tek turda bir değişim ve bir ada şifreleme verir.

$\mathbb{F}_{1019}$ üzerindeki üç eğri bölüm boyunca örnek olarak kullanılır. Asal eğri $y^2 = x^3 - 3x + 41$'in, bir asal sayı olan 1021 noktası vardır ve P-256'yı temsil eder. Süpertekil $y^2 = x^3 + x$ eğrisinin 1020 noktası ve $\mathbb{F}_{1019^2}$ içine bir eşleşmesi vardır. Anormal $y^2 = x^3 + 5x + 33$ eğrisinin tam $p$ tane, yani 1019 noktası vardır ve ayrık logaritması birkaç adımda çözülür. Örneklerin her sayısı, `examples/C9/curves` Go paketinden gelir. @fig:eccp-running asal eğrinin noktalarını gösterir.

::: figure fig:eccp-running {fig=c9-eccp-running width=0.5}
$\mathbb{F}_{1019}$ üzerindeki $y^2 = x^3 - 3x + 41$ asal eğrisinin 1020 afin noktası; $O$ ile birlikte 1021 nokta vardır. Dağınık görünürler, ama kesikli doğruya göre simetriktirler, çünkü $(x, y)$ de $(x, -y)$ de noktadır. İşaretli noktalar $G = (2, 166)$, $2G = (974, 532)$ ve @ex:eccp-invalid-curve içindeki $K = 437G = (678, 407)$ açık anahtarıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kullanımdaki eğrileri, denklemlerini, mertebelerini ve karşılık geldikleri anahtar boyutlarını söylemek;
- bir alıcının bir noktanın eğri üzerinde olduğunu neden kontrol etmesi gerektiğini açıklamak ve eksik bir kontrolden yararlanan bir saldırının sorgularını saymak;
- $d$ bir kare olmadığında Edwards toplama işleminin istisnası olmadığını ispatlamak ve Edwards biçimi, Montgomery biçimi ve merdiven arasında geçiş yapmak;
- bir skaler katı bir endomorfizmayla iki yarıya ayırmak;
- $p$ noktalı bir eğride ayrık logaritmayı $p^2$ modülüne yükseltmeyle çözmek;
- bir grubun gömme derecesini hesaplamak ve bir ayrık logaritmayı Weil eşleşmesiyle sonlu bir cisme taşımak;
- değiştirilmiş bir eşleşmeyi Joux'nun değişimi ile Boneh ve Franklin'in şifreleme şeması için kullanmak ve bunların varsayımlarını ifade etmek;
- süpertekil izojeni çizgesini, Charles, Goren ve Lauter'in özet fonksiyonunu ve 2022 saldırısının neyi kırdığını betimlemek.

## Ön koşullar

T4'ten Weierstrass biçimindeki bir eğrinin [[group-law-elliptic|grup işlemi]] (@thm:glaw-group-law), [[torsion-point|burulma]] ve @thm:tors-filtration ile verilen filtrasyon ve bir asal modülünde [[reduction-of-curve|indirgeme]] (@thm:tors-reduction-injective) gerekir. Sonlu cisimler bölümünden [[hasse-bound|Hasse sınırı]] (@thm:ecff-hasse) ve [[supersingular-curve|süpertekil eğriler]] (@def:ecff-supersingular) gerekir. Kriptografi bölümünden [[elliptic-discrete-logarithm|eliptik ayrık logaritma]] (@def:eccr-dlp), [[montgomery-ladder|Montgomery merdiveni]] (@alg:eccr-ladder), Pohlig ve Hellman (@prop:eccr-pohlig-hellman) ve rho sınırı (@thm:eccr-rho-bound) gerekir. İzojeniler bölümünden [[isogeny|izojeniler]], Vélu formülleri (@thm:isog-velu), [[weil-pairing|Weil eşleşmesi]] (@def:isog-weil-pairing, @thm:isog-weil-properties) ve Miller algoritması (@alg:isog-miller) gerekir. Kısım 7.8, @def:cmul-class-number ile verilen sınıf sayısını kullanır. A5'ten [[finite-field|sonlu cisimler]] (@thm:ffld-existence) gerekir. Bu ciltten Bölüm 6'nın Diffie-Hellman problemleri (@def:dlgc-cdh, @def:dlgc-ddh), Bölüm 5'in açık anahtarlı şifrelemesi ve Bölüm 4'ün rastgele kâhini (@def:hmsg-random-oracle) gerekir. Bir eğrinin noktaları, T4'teki gibi toplamlarla yazılır: $kP$, $P$'nin $k$ katıdır ve $O$ sonsuzdaki noktadır.
