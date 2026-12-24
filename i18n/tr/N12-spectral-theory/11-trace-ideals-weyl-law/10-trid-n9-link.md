---
title: "N9 ile bağlantı: kıskaçlama ile Weyl yasası"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/10-trid-n9-link.md
source_hash: "360be740"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Weyl yasasının iki ispatı {#sec:trid-link-n9 link=N9}

N9, Weyl yasasını @thm:psv-weyl teoreminde, sınırı sıfır ölçülü olan sınırlı bir bölge için ispatlar. İspatı $U$'yu, bir ızgaranın Dirichlet koşuluyla alınan, $U$'nun içindeki küpleri ile Neumann koşuluyla alınan, $U$ ile kesişen küpleri arasında kıskaca alır. Küplerin özdeğerlerini @lem:psv-cube ile sayar (@fig:psv-bracketing). Hata, sınırla kesişen küplerden gelir.

@thm:trid-weyl-law teoreminin ispatı yalnızca Dirichlet tarafını kullanır: alt sınır için N9'daki gibi $U$'nun içindeki küpleri, üst sınır için ise, hiçbir dış küp olmadan, serbest ısı çekirdeğini (@prop:trid-heat-upper). Demek ki sonlu ölçülü her açık küme için geçerlidir; örneğin @ex:trid-disks örneğindeki küme için. Bedeli Tauber adımıdır: @thm:trid-karamata, $N(\lambda)$ için hiçbir hız vermez; @thm:trid-heat-trace ise iz için $O(\sqrt t)$ hızını verir.

| | N9, @thm:psv-weyl | bu bölüm, @thm:trid-weyl-law |
| --- | --- | --- |
| bölgeler | sınırlı, sınırı sıfır ölçülü | açık, sonlu ölçülü |
| üst sınır | Neumann küpleri | ısı çekirdeğinin baskınlığı |
| kalan | sınırdaki küplerden | yalnızca izde |

@ex:psv-count örneğindeki tablo, karenin ve diskin sayma fonksiyonlarını gösterir; @sec:trid-computing ise izi aynı özdeğerlerden hesaplar.
