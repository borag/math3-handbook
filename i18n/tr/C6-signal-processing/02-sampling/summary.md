---
title: "Özet"
source: content/C6-signal-processing/02-sampling/summary.md
source_hash: "355bbae9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $F$ hızında $\nu$ ve $|\nu - jF|$ tonlarının kosinüs örnekleri aynıdır. $[0, \frac F2]$ içinde böyle yalnız bir frekans vardır (@prop:smpl-folding, @alg:smpl-fold).
- Örneklerin spektrumu, $\hat f$'nin $F$'nin katları kadar kaydırılmış kopyalarının toplamının $F$ katıdır (@thm:smpl-spectrum).
- $\sqrt F \operatorname{sinc}(Ft - n)$ fonksiyonları $\mathcal{B}_F$'nin bir tam ortonormal sistemidir (@thm:smpl-orthonormal). Demek ki örneklemeden önceki ideal filtre en iyi yaklaşımı verir (@prop:smpl-prefilter).
- Nyquist hızının $\lambda > 1$ katında hızlı çekirdekler vardır ve örneklerdeki küçük hatalar küçük kalır (@prop:smpl-fast-kernel). Sonlu sayıda kayıp örnek bir doğrusal sistemin çözümüdür (@thm:smpl-missing).
- Bir tutmanın çarpanı $\operatorname{sinc}(\frac \xi F)$'dir; bu, $\frac F2$'de $-3.92$ dB'dir. Doğru parçalarının çarpanı bunun karesidir (@prop:smpl-hold).
- Hata düzgün dağılmışsa, $B$ bitle tam bir sinüsün sinyal-gürültü oranı $6.02\, B + 1.76$ dB'dir (@prop:smpl-quantization-snr). Çıkarılan titretme gürültüsü hatayı düzgün dağılımlı ve girdiden bağımsız kılar (@thm:smpl-dither).
- Bir sigma-delta dönüştürücü bitler gönderir ve $[-1, 1]$ içinde bir durum tutar (@lem:smpl-sigma-delta-state). Filtrelenmiş bitlerin hatası en çok $\frac C\lambda$'dır (@thm:smpl-sigma-delta).
- $\pm[a, b]$ bantlarındaki bir sinyal, $\frac{a}{b - a}$ bir tam sayıysa $2(b - a)$ hızına ihtiyaç duyar (@prop:smpl-bandpass). Boşlukları en çok $\delta < \frac1W$ olan düzensiz örnekler, $f$'yi çarpanı $\delta W$ olan bir iterasyonla belirler (@thm:smpl-irregular).
- Alt örnekleme spektrumun $M$ gerilmiş kopyasını toplar, üst örnekleme spektrumu sıkıştırır (@prop:smpl-resampling).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{B}_F$ | $L^2(\mathbb{R})$'deki, $[-F/2, F/2]$'ye bant sınırlı fonksiyonların uzayı | @sec:smpl-space |
| $P_F$ | $[-F/2, F/2]$ içindeki frekansları tutan ve ötekileri gideren ideal filtre | @sec:smpl-space |
| $Hx$ | bir $x$ sinyalinin, her örneği bir sonrakine kadar tutan sıfırıncı mertebeden tutması | @sec:smpl-hold |
| $Lx$ | bir $x$ sinyalinin örneklerini doğru parçalarıyla birleştiren fonksiyon | @sec:smpl-hold |
| $Q(x)$ | düzgün niceleyici, $\Delta$ adımının $x$'e en yakın katı | @sec:smpl-quantization |
| $\downarrow_M x$ | alt örnekleme; bir $x$ sinyalinin $M$'nin katlarındaki değerlerini tutar | @sec:smpl-rate |
| $\uparrow_M x$ | üst örnekleme; bir $x$ sinyalinin her değerinden sonra $M - 1$ sıfır koyar | @sec:smpl-rate |
