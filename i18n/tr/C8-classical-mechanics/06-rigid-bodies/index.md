---
title: "Katı cisimler"
source: content/C8-classical-mechanics/06-rigid-bodies/index.md
source_hash: "58cea503"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kitabı bir lastik bantla kapalı tutun ve üç ekseninden biri etrafında dönecek biçimde havaya atın. En uzun ekseni etrafında sakin sakin döner, kapaklardan geçen eksen etrafında da öyle. Üçüncü eksen etrafında ise öyle dönmez: kitap, @fig:rigb-opening içindeki resimde olduğu gibi, havada takla atar. Daha dikkatli atarak bunu önleyemezsiniz. Neden?

::: figure fig:rigb-opening {fig=c8-rigb-opening width=1.0}
Orta ekseni (ok) etrafında döndürülerek atılan bir kutu, dört anda. Ok kutuda sabittir ve açısal momentumun düşey olan yönünün yakınında başlar. İki takla arasındaki $T_f$ süresinden sonra aşağıyı gösterir; oysa hiçbir kuvvet kutuyu ters çevirmez.
:::

Sabit bir nokta etrafında dönen bir cismin konumları $SO(3)$ grubunu oluşturur. Bir hareket bu grupta bir eğridir ve hızı bir vektördür: açısal hız. Bu vektörü cisim de ölçebilir, uzaydaki bir gözlemci de; ikisi iki farklı cevap bulur. Cismin çatısında serbest hareket, Euler'in bulduğu üç denkleme uyar. Bunların iki sabiti vardır ve kitap hakkındaki soruyu bu iki sabit cevaplar. Yer çekimiyle cisim bir topaç olur. O zaman Bölüm 5'in simetrileri, simetrik topaç için yeterli sayıda sabit verir ve topacın dik durması için ne kadar hızlı dönmesi gerektiğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir katı cismin konumunu bir dönmeyle ve, işe yaradıkları yerde, Euler açılarıyla betimlemek;
- cisimdeki açısal hız ile uzaydaki açısal hız arasında geçiş yapmak;
- bir eylemsizlik tensörünü hesaplamak ve onu başka bir sabit noktaya taşımak;
- Euler denklemlerini türetmek ve iki integralini kullanmak;
- serbest bir cismin hangi dönmelerinin kararlı olduğuna karar vermek ve iki takla arasındaki süreyi hesaplamak;
- simetrik topacı bir serbestlik derecesine indirgemek ve dik durduğu hızı bulmak;
- bir dönmeyi, sonuç bir dönme olarak kalacak biçimde hesaplamak.

## Ön koşullar

G4'ten [[lie-group|Lie grupları]] gerekir: $SO(3)$ manifoldu (@thm:smf-so3), vektörel çarpım olarak Lie cebiri (@prop:lgp-so3-cross), Rodrigues formülü (@prop:lgp-rodrigues) ve birim kuaterniyonlar (@thm:lgp-su2-so3). A1'den [[principal-axes|esas eksenler]] (@cor:principal-axes) gerekir. N2'den [[moment-of-inertia|eylemsizlik momenti]] (@def:moment-of-inertia) ve [[centre-of-mass|kütle merkezi]] (@def:centre-of-mass) gerekir. N4'ten kararlılık (@def:lyap-stable), Lyapunov ve Chetaev teoremleri (@thm:lyap-stability, @thm:lyap-chetaev) ve bir çukurdaki hareket (@prop:phpl-period) gerekir. Bu ciltten [[angular-momentum|açısal momentum]] (@def:nwtn-angular-momentum), [[natural-mechanical-system|doğal sistemler]] (@def:lagm-natural-system) ve [[dalembert-principle|d'Alembert ilkesi]] (@thm:lagm-dalembert) gerekir. Yine bu ciltten Noether teoremi (@thm:symn-noether) gerekir.
