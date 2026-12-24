---
title: D4'te Talagrand eşitsizliği
source: content/P8-high-dimensional-probability/04-convex-distance/09-tcd-link.md
source_hash: "b9fc3570"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu çarpımlar ve çizgeler {#sec:tcd-d4-link link=D4}

D4 Bölüm 7, [[talagrand-inequality|Talagrand eşitsizliği]]ni sonlu çarpımlar için ispatlar (@thm:expo-talagrand). Orada [[convex-distance|dışbükey uzaklık]], $0$'dan örüntülerin örtüsüne olan uzaklık olarak tanımlanır; bu, buradaki @eq:tcd-hull eşitliğidir. Tümevarım aynıdır. Sonlu bir çarpımda bütün fonksiyonlar ölçülebilirdir, bu yüzden @lem:tcd-measurable gerekli değildir.

Oradaki uygulamalar, bir rastgele çizgenin ayrıt sayısı ya da en uzun artan alt dizinin uzunluğu gibi bir [[certifiable-function|sertifikalanabilir fonksiyon]] içindir (@def:expo-certifiable). İkincisi için @thm:expo-lis, @cor:tcd-increasing ile aynı sınırdır. Sertifikalanabilir bir fonksiyon tam sayı değerler alır ve $f(x) \ge s$ olduğu en çok $s$ koordinatla sertifikalanır. Fonksiyon ayrıca her koordinatla en çok $1$ değişiyorsa, @eq:tcd-weights, $f(x)$ değeri için bir sertifika üzerinde $\alpha_i(x) = 1$ ile sağlanır. Böylece $\lvert \alpha(x) \rvert^2 \le f(x)$ olur ve @prop:tcd-self, @thm:expo-certifiable teoremini içerir.
