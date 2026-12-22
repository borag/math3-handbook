---
title: "Özdeşlik tipi ve univalence'a kısa bir bakış"
source: content/F7-type-theory/11-identity-types/index.md
source_hash: "9c28fd4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8 eşitliği tek kurucusu olan bir tümevarımsal aile olarak bildirdi, Bölüm 9 ise onu bir çekirdekte denetledi. Bu bölüm $a = b$ ispatının ne olduğunu soruyor ve iki cevap veriyor. Lean'de bir eşitliğin ispatı içerik taşımaz: eşitlik bir önermedir ve ispatlarından herhangi ikisi eşittir. Martin-Löf'ün tip teorisinde bir eşitliğin ispatı bilgi taşıyabilir ve doğru resim, bir uzayın iki noktası arasındaki bir yoldur. @fig:idty-opening içindeki resim bunu gösteriyor.

::: figure fig:idty-opening {fig=f7-idty-opening width=1.0}
Deliği olan bir uzayın iki noktası $a$ ve $b$ ile $a$'dan $b$'ye giden iki yol $p$ ve $q$. Her yol, $\mathrm{Id}_A(a, b)$ için bir ispattır. Solda iki yol deliğin aynı yanından dolanır ve boyalı bant olarak çizilen bir homotopi $p$'yi $q$'ya taşır: bu, $\mathrm{Id}_{\mathrm{Id}_A(a, b)}(p, q)$ için bir ispattır. Sağda yollar deliğin farklı yanlarından dolanır ve onları birleştiren bir homotopi yoktur.
:::

Bölüm, özdeşlik tipinin kurallarını J eleyicisiyle birlikte verir, yolların bir grupoit oluşturduğunu yol tümevarımıyla ispatlar ve taşıma işlemiyle terimleri yollar boyunca taşır. Sonra bir eşitliğin herhangi iki ispatının eşit olup olmadığını sorar. Kurallar bu soruyu karara bağlamaz ve Hofmann ile Streicher'in bir modeli bunu gösterir. Fonksiyon genişlemesi de karara bağlanmaz. Son kısım tipleri uzaylar olarak okur, denklikleri tanımlar ve Voevodsky'nin, denk tiplerin eşit olduğunu söyleyen univalence aksiyomunu ifade eder. Univalence Lean ile çelişir ve bölüm bunu Lean'de ispatlar. Go paketi `examples/F7/idty`, özdeşlik tipini Bölüm 9'un çekirdeğine ekler ve grupoit yasalarının ispatlarını yol tümevarımıyla denetler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- özdeşlik tipinin kurallarını, J'yi ve onun hesaplama kuralını ifade etmek ve yol tümevarımını kullanmak;
- yolların grupoit yasalarını ispatlamak ve bir yol boyunca taşımayı hesaplamak;
- özdeşlik ispatlarının tekliğini ve K aksiyomunu ifade etmek, bunların denk olduğunu ispatlamak ve kuralların neden bunları ispatlamadığını söylemek;
- fonksiyon genişlemesinin ne eklediğini ve Lean'in bunu nereden aldığını söylemek;
- büzülebilir tipleri, önermeleri, kümeleri ve çift tersinir dönüşümleri tanımlamak ve univalence aksiyomunu ifade etmek;
- univalence'ın Lean ile çeliştiğini ispatlamak ve Mathlib'in onun yerine ne kullandığını söylemek.

## Ön koşullar

F4'ten Lean'deki eşitliği ve bir eleme olarak yeniden yazmayı (@prop:tac-rw-is-eq-rec), bölüm tiplerinden fonksiyon genişlemesini (@prop:sfq-funext-from-quot) bilmeniz gerekir. Bölüm 7'den Π-tiplerini (@def:dept-pi), Σ-tiplerini (@def:dept-sigma) ve çevrimi (@def:dept-conversion) bilmeniz gerekir. Bölüm 8'den özyineleyicileri (@def:indt-recursor) ve tümevarımsal aileleri (@def:indt-family) bilmeniz gerekir. Bölüm 9'dan hesabın kurallarını (@def:cic-judgement) ve çekirdeğini (@alg:cic-kernel) bilmeniz gerekir.
