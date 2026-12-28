---
title: RSA
source: content/C9-cryptography/05-rsa-encryption/index.md
source_hash: "396d0df3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hiç karşılaşmamış iki kişi bir sırrı paylaşmak istiyor ve aralarındaki her mesaj açık bir hattan geçiyor. Bölüm 1-4'ün bütün şifreleri, iki tarafta da zaten bulunan bir anahtarla başlar. O ilk anahtar nereden gelir? 1976'da Diffie ve Hellman bir cevap önerdiler: anahtarı iki parçaya ayırın [@diffie1976]. Bir parça kilitler, diğeri açar. Kilit herkese verilebilir ve onu yalnızca sahibi açabilir. Bir yıl sonra Rivest, Shamir ve Adleman tam sayılarda böyle bir kilit buldular [@rivest1978]. Bir sayının $N = pq$ modülünde $e$ kuvvetini alın; bu kuvveti yalnızca $p$ ve $q$'yu bilen kişi geri alabilir.

::: figure fig:rsac-hybrid {fig=c9-rsac-hybrid width=0.9}
Bir mesajın açık bir anahtar altındaki yolculuğu. Gönderen, simetrik bir şifre için yeni bir $k$ anahtarı çeker ve onu alıcının $pk$ açık anahtarıyla kilitler. Mesaj $k$ altında gider. Alıcı birinci parçayı $sk$ gizli anahtarıyla, sonra ikinci parçayı $k$ ile açar. @sec:rsac-hybrid, bu ikilinin iki parçası kadar güvenli olduğunu ispatlar.
:::

Açık anahtarlı işlemler yavaştır, bu yüzden @fig:rsac-hybrid ile gösterildiği gibi kilit yalnızca kısa bir anahtarı tutar, mesajı ise Bölüm 3'ün simetrik bir şifresi taşır.

F1 kilidin işlediğini gösterir: şifre çözme mesajı geri verir. Bu bölüm, kilidin güvenli olup olmadığını ve “güvenli” sözcüğünün burada ne anlama geldiğini sorar. Cevabın iki parçası vardır. Birincisi bir tanımdır: Bölüm 3'ün, açık bir anahtarla oynanan oyunları. İkincisi bir varsayımdır: çarpanlar olmadan kuvvet dönüşümünün tersini almak zordur. Ders kitabı RSA'sı denen yalın kuvvet dönüşümü tanımı sağlamaz. Bölümdeki üç yapı bir ispatla birlikte gelir. Hibrit şema iki parçası kadar güvenlidir. RSA kuvveti altındaki rastgele bir noktanın özetini alan bir mekanizma, RSA problemi zor olduğunda güvenlidir. Goldwasser-Micali şeması, kareleri tanımak zor olduğunda güvenlidir. Bunu küçük oyuncak sayılardaki saldırılarla gösteriyoruz ve her saldırı bir tanımın ya da bir parametrenin neden gerekli olduğunu gösterir.

Bölümün bütün örnekleri aynı anahtarı, yani örnek anahtarı kullanır. Modül $N = 1019 \cdot 1013 = 1\,032\,247$'dir; anahtar ve mesajı her kısımda geri gelir. Sayılar küçüktür, böylece her adımı elle ya da birkaç satır kodla kontrol edebilirsiniz. Gerçek modüller en az 2048 bitliktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- açık anahtarlı bir şifreleme şemasını ve onun seçilmiş açık metinler ve seçilmiş şifreli metinler altındaki güvenliğini tanımlamak ve tek bir meydan okuma mesajının yettiğini ispatlamak;
- bir anahtar kapsülleme mekanizmasından ve simetrik bir şifreden hibrit bir şema kurmak ve güvenliğini iki parçanın güvenliğinden ispatlamak;
- RSA problemini ifade etmek ve $N$'nin çarpanlarını bir $e$ ve $d$ üs ikilisinden hesaplamak;
- ders kitabı RSA'sının neden güvenli olmadığını açıklamak ve $e = 3$ ile üç kullanıcıya gönderilen bir mesajı elde etmek;
- küçük bir gizli üssü $e/N$'nin sürekli kesrinden bulmak ve yöntemin işlediğini ispatlamak;
- rastgele bir kâhinle RSA'nın, seçilmiş şifreli metinler altında güvenli bir anahtar kapsülleme mekanizması verdiğini ispatlamak, OAEP'yi ve sonucunu ifade etmek;
- $N$ modülünde kare almanın tersini almanın $N$'yi çarpanlara ayırmak kadar zor olduğunu ispatlamak ve Goldwasser-Micali şemasının güvenliğini ispatlamak;
- küçük bir sayıyı karesel elekle çarpanlara ayırmak ve $N$'nin bir çarpanını tersinir bir elemanın mertebesinden bulmak.

## Ön koşullar

F1'den [[rsa|RSA]] ve doğruluğunun ispatı (@prop:pc-rsa-correct), [[euler-phi|Euler fonksiyonu]] ve [[chinese-remainder-theorem|Çin kalan teoremi]] gerekir. T1'den Çin kalan dönüşümü (@thm:zn-crt-map), $N$ modülünde [[modular-exponentiation|hızlı kuvvetler]] (@alg:zn-power-mod), tersinir bir elemanın mertebesi ve [[carmichael-function|Carmichael fonksiyonu]] $\lambda_C(N)$ (@def:ord-order, @def:ord-carmichael), $N$ modülündeki [[quadratic-residue|karesel kalanlar]] (@prop:qres-mod-n-count) ve [[jacobi-symbol|Jacobi sembolü]] (@def:rcp-jacobi) gerekir. Ayrıca sürekli kesirlerin [[cf-convergent|yakınsayanları]] (@def:cfr-convergent, @thm:cfr-recurrence) ve T1'in çarpanlara ayırma yöntemleriyle (@alg:prt-pollard-rho) birlikte [[smooth-number|pürüzsüz sayılar]] gerekir. Bu cildin Bölüm 1'inden [[security-game|güvenlik oyunları]] (@def:secd-game), [[adversary-advantage|avantaj]] (@def:secd-advantage, @prop:secd-two-forms), [[negligible-function|ihmal edilebilir fonksiyonlar]] (@def:secd-negligible) ve [[security-reduction|indirgemeler]] (@def:secd-reduction) gerekir. Bölüm 3'ten simetrik bir şifre için seçilmiş açık metinler altında ve seçilmiş şifreli metinler altında güvenlik gerekir. Bölüm 4'ten yalnızca @sec:rsac-padding için [[random-oracle-model|rastgele kâhin modeli]] (@def:hmsg-random-oracle) gerekir.
