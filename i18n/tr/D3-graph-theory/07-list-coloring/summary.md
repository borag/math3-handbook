---
title: Özet
source: content/D3-graph-theory/07-list-coloring/summary.md
source_hash: "48f2db5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir liste ataması $L$, her köşeye bir renk kümesi verir. Bir $L$-boyaması ise her rengi köşesinin listesinden alan bir uygun boyamadır. Boyutu $k$ olan her liste ataması için bir $L$-boyaması varsa çizge $k$-seçilebilirdir. $\operatorname{ch}(G)$ seçim sayısı, böyle en küçük $k$'dir. Bu sayı $\chi \le \operatorname{ch} \le \operatorname{col} \le \Delta + 1$ eşitsizliğini sağlar.
- $\operatorname{ch}$ ile $\chi$ arasındaki fark sınırsızdır: $m = \binom{2k-1}{k}$ için $K_{m,m}$ iki parçalıdır ve $k$-seçilebilir değildir. $K_{3,3}$ 2-seçilebilir değildir.
- Erdős, Rubin ve Taylor: bağlantılı bir çizge ancak ve ancak göbeği $K_1$, çift uzunlukta bir döngü ya da $\theta_{2,2,2m}$ ise 2-seçilebilirdir. Çift uzunlukta döngüler ve $K_{2,3}$ 2-seçilebilirdir.
- Bağlantılı bir çizge, Gallai ağacı değilse, boyutları $\deg(v)$ olan listelerden bir boyamaya sahiptir. 2-bağlantılı çizgelerde, listeleri farklı olan bir ayrıt açgözlü sıraya boşluk sağlar. Listeler eşitse durum Brooks teoremine indirgenir.
- Thomassen teoremi: dış köşelerden ikisi komşu ve önceden boyalı olan bir yakın üçgenlemede, dış döngüde boyutu 3, içeride boyutu 5 olan listeler yeter. Tümevarım çizgeyi bir kiriş boyunca ayırır ya da bir dış köşeyi kaldırıp onun iki rengini yedekte tutar. Böylece her düzlemsel çizge 5-seçilebilirdir.
- Bazı düzlemsel çizgeler 4-seçilebilir değildir (Voigt): bir düzeneğin kopyaları, bir ayrıtta kötü bir renk ikilisini zorlar. Üçgensiz düzlemsel çizgeler 4-seçilebilirdir ve düzlemsel iki parçalı çizgeler yönlendirmeler üzerine Alon-Tarsi teoremiyle 3-seçilebilirdir.
- Bir yönlü çizgenin çekirdeği, diğer her köşeden bir yay alan bağımsız bir kümedir. Bir yönlendirme çekirdek-mükemmelse, çıkış derecelerinden uzun listeler yeter.
- Galvin teoremi: iki parçalı çizgelerde $\operatorname{ch}' = \Delta$ olur. Kararlı eşlemeler, ayrıt çizgesinin çıkış dereceleri en çok $\Delta - 1$ olan bir yönlendirmesinin çekirdeklerini verir. Tüm çoklu çizgeler için $\operatorname{ch}' = \chi'$ olduğunu söyleyen liste boyama sanısı hâlâ çözülmemiştir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$ | bir liste ataması | @sec:lcol-lists |
| $\operatorname{ch}(G)$ | $G$'nin seçim sayısı | @sec:lcol-lists |
| $\theta_{a,b,c}$ | uzunlukları $a$, $b$, $c$ olan üç iç ayrık yolla birleştirilmiş iki köşe | @sec:lcol-two-choosable |
| $\operatorname{ch}'(G)$ | $G$'nin liste kromatik indeksi | @sec:lcol-galvin |
