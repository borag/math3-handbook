---
title: Özet
source: content/P5-information-theory/07-channel-capacity/summary.md
source_hash: "b9d323d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kanalın kapasitesi, bütün girdi dağılımları üzerinden en büyük bilgidir. Maksimum vardır ve en çok $\log \min(|\mathcal{X}|, |\mathcal{Y}|)$'dir (@thm:cpty-exists).
- @lem:cpty-compensation özdeşliğinden, çıktılar üzerindeki her $r$ dağılımı $\max_x D(W_x \,\Vert\, r)$ üst sınırını verir.
- Bir girdi dağılımı ancak ve ancak kullanılan her harfin çıktı dağılımından ıraksaması aynıysa ve hiçbir harfin ıraksaması daha büyük değilse en iyidir (@thm:cpty-kkt). Bu sayı $C$'dir.
- Demek ki $C$, satırların tek bir $q^*$ merkezi etrafındaki yarıçapıdır; $q^*$ her en iyi girdi dağılımının çıktı dağılımıdır (@cor:cpty-minimax).
- Simetrik bir kanal için düzgün dağılım en iyidir (@thm:cpty-symmetric). Kapasiteler ikili simetrik kanal için $1 - h(\varepsilon)$, silinti kanalı için $1 - \alpha$ ve daktilo için $\log 13$'tür (@prop:cpty-examples).
- Blahut-Arimoto algoritması her ağırlığı, 2'nin üssü ıraksama olan kuvvetiyle çarpar. $t$ adımdan sonra hatası en çok $\frac1t \log |\mathcal{X}|$'tir ve her adım iki taraftan da sınır verir (@thm:cpty-blahut-arimoto).
- Belleksiz ve geri beslemesiz $n$ kullanım için bilgi, en çok kullanımlar üzerinden toplam kadardır (@thm:cpty-n-letters). Yan yana kapasiteler toplanır (@cor:cpty-product). Bir seçim için $2^C$ sayıları toplanır (@prop:cpty-sum).
- Sıfır hata kapasitesi, $\frac1n \log \alpha_n$'nin limitidir (@prop:cpty-zero-limit). 0 ile $C$ arasındadır ve yalnızca hangi harflerin karıştırılabildiğine bağlıdır.
- Bir metni sonlu sayıda kaynaktan hangisinin yazdığını bilmemenin en küçük bedeli, kaynaklardan metinlere giden kanalın kapasitesidir (@thm:cpty-redundancy).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W^n$ | kelimeler için kanal, $W$'nin belleksiz $n$ kullanımı | @sec:cpty-channels |
| $C(W)$, $C$ | kullanım başına bit cinsinden kapasite | @sec:cpty-capacity |
| $q^*$ | bütün en iyi girdi dağılımlarının çıktı dağılımı | @sec:cpty-kkt |
| $p_t$ | algoritmanın $t$ adımındaki girdi dağılımı | @sec:cpty-blahut |
| $\alpha_n$ | $n$ uzunluğunda, hiçbir ikisi karıştırılamayan kelimelerin en büyük sayısı | @sec:cpty-composition |
| $C_0(W)$ | sıfır hata kapasitesi | @sec:cpty-composition |
| $R(\Theta)$ | $\Theta$'daki hangi kaynağın iş başında olduğunu bilmemenin bedeli | @sec:cpty-redundancy |
