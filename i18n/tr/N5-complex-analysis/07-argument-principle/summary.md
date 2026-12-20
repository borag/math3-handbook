---
title: Özet
source: content/N5-complex-analysis/07-argument-principle/summary.md
source_hash: "73ae60a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Logaritmik türev $f'/f$ çarpımları toplamlara dönüştürür (@def:argp-log-derivative, @eq:argp-log-rules). Mertebesi $m$ olan bir sıfırda rezidüsü $m$, mertebesi $m$ olan bir kutupta rezidüsü $-m$ olur (@prop:argp-log-derivative-residues).
- Argüman ilkesi: $\gamma$ eğrisi $D$ bölgesinin çevresini bir kez dolaşıyorsa ve $f$, $\gamma^*$ üzerinde sıfırı ya da kutbu olmayan meromorf bir fonksiyon ise, $\frac{1}{2\pi i} \oint_\gamma f'/f \, dz$ değeri $D$ içindeki sıfır sayısı ile kutup sayısının farkıdır. Bu değer, $f \circ \gamma$ eğrisinin $0$ noktasına göre indisidir (@thm:argp-argument-principle, @eq:argp-winding).
- Rouché teoremi: eğri üzerinde $|f - g| < |f|$ ise $f$ ve $g$ fonksiyonlarının içeride aynı sayıda sıfırı vardır (@thm:argp-rouche). Teorem disklerdeki ve dairesel halkalardaki sıfırları sayar ve köklerin katsayılara sürekli olarak bağlı olduğunu gösterir (@cor:argp-roots-continuous).
- $f - f(a)$ fonksiyonunun mertebesi $m$ olan bir sıfırının yakınında, $\varphi'(a) \ne 0$ olacak biçimde $f = f(a) + \varphi^m$ yazılır (@thm:argp-local-form). Bir bölge üzerindeki sabit olmayan her holomorf fonksiyon bir açık dönüşümdür (@thm:argp-open-mapping). Yalınkat bir fonksiyon için $f' \ne 0$ olur ve fonksiyonun holomorf bir tersi vardır (@def:argp-univalent, @prop:argp-univalent-derivative, @thm:argp-inverse).
- Hurwitz teoremi: $f_n \to f \not\equiv 0$ yakınsaması yerel düzgün ise $f_n$ fonksiyonlarının sıfırları $f$ fonksiyonunun sıfırlarına yakınsar (@thm:argp-hurwitz). Yalınkat fonksiyonların limitleri yalınkattır ya da sabittir (@cor:argp-univalent-limits).
- $z^p f'/f$ ifadesinin integralleri sıfırların kuvvet toplamlarıdır ve Newton özdeşlikleri bu sıfırlara sahip polinomu verir (@thm:argp-power-sums, @eq:argp-newton, @alg:argp-power-sums). Argümandaki küçük değişimler toplanarak bir çokgenin içindeki sıfırların sayısını verir (@alg:argp-count).
- Sıfırları sol yarı düzlemde bulunan gerçek katsayılı bir polinoma kararlı denir. $p(iy)$ ifadesinin argümanındaki değişim $\pi (L - R)$ olur (@prop:argp-imaginary-axis). Routh ve Hurwitz ölçütleri ile Nyquist ölçütü kararlılığı belirler (@thm:argp-routh-hurwitz, @thm:argp-nyquist).
