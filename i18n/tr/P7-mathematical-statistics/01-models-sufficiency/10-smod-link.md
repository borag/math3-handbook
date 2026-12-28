---
title: P3'teki üstel aileler ve büyük sapmalar
source: content/P7-mathematical-statistics/01-models-sufficiency/10-smod-link.md
source_hash: "0ca6a59c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üstel eğme ve maksimum entropi {#sec:smod-link-entropy link=P3}

$0 \in \Xi$ ve $k = 1$ olsun. O zaman $T$'nin $P_\eta$ altındaki dağılımı, $T$'nin $P_0$ altındaki dağılımının eğilmiş dağılımıdır (@def:ldev-tilted). Burada $A(\eta) - A(0)$, P3'teki kümülant üreten fonksiyondur. Bir $T$ vektörü, $\Xi$'nin bir $\eta$ iç noktası ve $\mathcal{X}$ üzerinde $E_Q T = \nabla A(\eta)$ olan ve $\int \ln \frac{dQ}{dP_0} \, dQ$ integrali sonlu olan herhangi bir $Q$ dağılımı için şu geçerlidir:
$$ \int \ln \frac{dQ}{dP_0} \, dQ = \int \ln \frac{dQ}{dP_\eta} \, dQ + \langle \eta, E_Q T \rangle - A(\eta) + A(0) . $$ {#eq:smod-entropy}
Sağdaki birinci terim bir göreli entropidir, dolayısıyla en az $0$'dır ve yalnızca $Q = P_\eta$ için $0$'dır. $T$'nin ortalaması aynı olan bütün dağılımlar arasında $P_0$'a göreli entropi bakımından en yakın olan $P_\eta$ dağılımıdır.

**Her örneklem büyüklüğü için kısa istatistikler.** $T$'si sürekli olan bir üstel aileden alınan bir örneklemin, her $n$ için $k$ bileşenli sürekli bir yeterli istatistiği vardır. Aynı aralık üzerindeki pürüzsüz pozitif yoğunluklar için bu özelliği başka hiçbir ailenin taşımadığını **Pitman-Koopman-Darmois teoremi** (Pitman-Koopman-Darmois theorem) söyler. Teoremin Barndorff-Nielsen ve Pedersen'e ait biçimini ifade ediyoruz [@barndorffnielsenpedersen1968]. $k < n$ olsun ve $\mathcal{P}$'nin dağılımlarının, bir $I$ açık aralığı üzerinde türevi sürekli olan pozitif $p_P$ yoğunlukları olsun. $T \colon I^n \to \mathbb{R}^k$ sürekli olsun ve $P_0 \in \mathcal{P}$'yi sabitleyin. Her $P \in \mathcal{P}$ için $\prod_i p_P(x_i)/p_{P_0}(x_i)$ oranının her $x \in I^n$ noktasında $T(x)$'in bir fonksiyonu olduğunu varsayın. O zaman $\mathcal{P}$, en çok $k$ istatistikli bir üstel ailedir.

Üç koşul önemlidir. Aralık bütün dağılımlar için aynıdır: $(0, \theta)$ üzerindeki düzgün dağılımların maksimum istatistiği vardır. $T$ dönüşümü süreklidir; bu, @lem:smod-one-number içindeki sığdırmayı dışlar. Oran, yalnızca hemen her yerde değil, her noktada $T$'nin bir fonksiyonudur. Dört yıldızlı bir alıştırma $k = 1$ durumunu ispatlar.
