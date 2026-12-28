---
title: Özet
source: content/C9-cryptography/07-elliptic-curves/summary.md
source_hash: "fcbbedec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Grup işleminin formülleri $b$ katsayısını içermez. Bu yüzden, eğrisinin dışındaki bir noktayı çarpan bir alıcı başka bir eğri üzerinde hesap yapar ve oradaki küçük gruplar, anahtarı küçük asallar modülünde verir (@prop:eccp-invalid-curve, @alg:eccp-invalid-curve). Bir alıcı, her noktanın eğrisi üzerinde olduğunu, $O$ olmadığını ve, bir eş çarpan varsa, mertebesinin doğru olduğunu test etmelidir.
- $d$ kare olmayan bir eleman olduğunda bir $E_d$ Edwards eğrisi üzerinde tek bir formül, eşit olsun ya da olmasın, bütün nokta ikililerini toplar (@thm:eccp-edwards-complete). Montgomery biçimine giden $\psi$ dönüşümü bir izomorfizmadır ve o biçimde $P + Q$, $P - Q$ ve $2P$'nin birinci koordinatları, $P$, $Q$ ve $P - Q$'nunkilerden çıkar (@prop:eccp-montgomery-form). Bu, her anahtar için aynı adımları yapan merdiveni verir.
- Basamakları tek sayı olan bir pencere biçimi toplamalardan tasarruf eder (@eq:eccp-wnaf). $p \equiv 1 \pmod 3$ ile $y^2 = x^3 + b$ üzerinde $\phi(x, y) = (\beta x, y)$ dönüşümü $\lambda$ ile çarpma gibi etki eder ve $\Lambda$ kafesinin kısa bir tabanı $k$'yi yaklaşık $\sqrt{n}$ büyüklüğünde iki yarıya ayırır (@prop:eccp-glv).
- $\mathbb{F}_p$ üzerinde tam $p$ noktası olan bir eğri anormaldir. $\mathbb{Q}$'ya bir yükseltmeden sonra noktalardan $\mathbb{F}_p$'ye giden $\psi$ dönüşümü bir homomorfizmadır ve bir logaritma bir bölmeye dönüşür (@thm:eccp-anomalous, @alg:eccp-smart). Maliyet, $p^2$ modülünde $O(\log p)$ işlemdir.
- Weil eşleşmesi, asal $n$ mertebeli bir grubu $\mu_n \subseteq \mathbb{F}_{p^k}^\times$ içine birebir götürür; burada $k$ gömme derecesidir (@def:eccp-embedding-degree, @thm:eccp-mov). Küçük bir $k$ için eğri üzerindeki logaritma, indis hesabının işe yaradığı sonlu bir cisimdeki bir logaritmaya dönüşür (@alg:eccp-mov). Süpertekil eğrilerde $k = 2$'dir (@prop:eccp-supersingular-degree), rastgele bir eğrinin $k$'si ise genellikle büyüktür (@fig:eccp-degrees).
- Bir bozma dönüşümü $e_n$'yi, bir grup üzerinde $\hat{e}(P, P) \ne 1$ olan simetrik bir $\hat{e}$ eşleşmesine dönüştürür (@def:eccp-distortion, @prop:eccp-modified-pairing). Onunla karar Diffie-Hellman problemi kolaydır, ama bilineer problem yine de zor olabilir (@def:eccp-bdh). Üç taraf tek turda bir anahtar üzerinde anlaşır (@prop:eccp-joux).
- Boneh ve Franklin'in şemasında bir ad bir açık anahtardır ve bir otorite $sQ_{id}$ gizli anahtarını verir (@def:eccp-ibe, @eq:eccp-bf). Bilineer varsayım geçerliyse şema, rastgele kâhin modelinde, $e(q_E + 1)q_H$ çarpanı kadar bir kayıpla, seçilmiş açık metinler altında güvenlidir (@thm:eccp-boneh-franklin). Gerçek eşleşmeler, $k = 12$ olan BLS12-381 gibi, gömme derecesi küçük ve asal mertebeli alt grubu büyük olan eğriler kullanır (@eq:eccp-bls12).
- Süpertekil eğriler üzerinde 2-izojenilerin yürüyüşleri bir özet fonksiyonu verir ve bir çakışma, başlangıç eğrisinin bir tam sayı olmayan bir endomorfizmasını verir (@alg:eccp-cgl, @prop:eccp-cgl). SIDH burulma noktalarının görüntülerini yayımladı ve 2022 saldırısı sırrı bulmak için onları kullandı. CSIDH ve SQIsign böyle noktalar yayımlamaz ve problemlerinin zorluğu 2026 itibarıyla bir varsayımdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $E'$, $b'$ | $E$'den yalnızca $b$'de ayrılan bir $y^2 = x^3 + ax + b'$ eğrisi | @sec:eccp-opening |
| $E_d$ | $x^2 + y^2 = 1 + dx^2y^2$ Edwards eğrisi | @sec:eccp-edwards |
| $M_{A,B}$ | $Bv^2 = u^3 + Au^2 + u$ Montgomery eğrisi | @sec:eccp-edwards |
| $u(P)$ | bir Montgomery eğrisinin bir $P \ne O$ noktasının birinci koordinatı | @sec:eccp-edwards |
| $(X : Z)$ | merdivenin projektif birinci koordinatı | @sec:eccp-edwards |
| $n \operatorname{mods} 2^w$ | $n$'nin $2^w$ modülündeki $(-2^{w-1}, 2^{w-1})$ aralığında bulunan kalanı | @sec:eccp-endomorphisms |
| $\beta$ | $\mathbb{F}_p$ içinde mertebesi 3 olan bir eleman | @sec:eccp-endomorphisms |
| $\phi$ | $y^2 = x^3 + b$'nin $(x, y) \mapsto (\beta x, y)$ endomorfizması; Kısım 7.6'da ise $y^2 = x^3 + x$'in $(x, y) \mapsto (-x, iy)$ bozma dönüşümü | @sec:eccp-endomorphisms |
| $\Lambda$ | $a + b\lambda \equiv 0 \pmod n$ olan $(a, b)$ ikililerinin kafesi | @sec:eccp-endomorphisms |
| $\tilde{E}$, $\tilde{P}$ | $\mathbb{F}_p$ üzerinde bir eğri ve onun bir noktası; $\mathbb{Q}$ üzerindeki yükseltmeleri $E$ ve $P$'dir | @sec:eccp-anomalous |
| $E(p)$ | $\mathbb{Q}$ üzerindeki bir $E$ eğrisinin $p$ modülüne indirgenmesinin çekirdeği | @sec:eccp-anomalous |
| $t$ | indirgemenin çekirdeğindeki bir noktanın $x/y$ parametresi | @sec:eccp-anomalous |
| $\psi_P$ | algoritmanın hesapladığı $(t(pP)/p) \bmod p$ değeri | @sec:eccp-anomalous |
| $k$ | bir eğrinin bir $n$ asalına göre gömme derecesi | @sec:eccp-mov |
| $e_n$ | $E[n]$ üzerindeki Weil eşleşmesi | @sec:eccp-mov |
| $\mu_n$ | 1'in $n$. dereceden köklerinin grubu | @sec:eccp-mov |
| $\hat{e}$ | $e_n(Q, \phi(R))$ değiştirilmiş eşleşmesi | @sec:eccp-pairings |
| $\mathbb{G}$ | bir eşleşmeli grup üretme algoritmasının, toplamsal yazılan, asal $q$ mertebeli grubu | @sec:eccp-pairings |
| $\mathbb{G}_T$ | bir eşleşmenin, çarpımsal yazılan, hedef grubu | @sec:eccp-pairings |
| $\mathrm{Adv}_{\mathrm{BDH}}$ | bir algoritmanın bilineer Diffie-Hellman problemi için avantajı | @sec:eccp-pairings |
| $s$ | kimlik tabanlı şifrelemede otoritenin ana anahtarı | @sec:eccp-ibe |
| $P_{pub}$ | otoritenin $sP$ açık noktası | @sec:eccp-ibe |
| $H_1$ | Boneh ve Franklin'in şemasında dizgilerden noktalara giden özet fonksiyonu | @sec:eccp-ibe |
| $Q_{id}$ | bir kimliğin $H_1(id)$ noktası | @sec:eccp-ibe |
| $d_{id}$ | bir kimliğin $sQ_{id}$ gizli anahtarı | @sec:eccp-ibe |
| $q_E$ | bir saldırganın anahtar isteklerinin sayısı | @sec:eccp-ibe |
| $q_H$ | bir saldırganın $H_2$'ye yaptığı sorguların sayısı | @sec:eccp-ibe |
| $\chi$ | BLS12 ailesinden bir eğrinin parametresi | @sec:eccp-ibe |
| $r$ | BLS12 ailesinden bir eğrinin büyük alt grubunun asal mertebesi | @sec:eccp-ibe |
| $h$ | BLS12 ailesinden bir eğrinin eş çarpanı | @sec:eccp-ibe |
| $j(E)$ | bir eğrinin $j$-değişmezi, özet fonksiyonunun çıktısı | @sec:eccp-isogenies |
| $\ell_A^{e_A}$, $\ell_B^{e_B}$ | SIDH'deki gizli izojenilerin dereceleri | @sec:eccp-isogenies |
