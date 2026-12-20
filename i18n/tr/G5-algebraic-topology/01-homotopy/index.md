---
title: Homotopi ve homotopi denkliği
source: content/G5-algebraic-topology/01-homotopy/index.md
source_hash: "b6c090b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eski bir şaka, bir topologun kahve fincanıyla çöreği ayırt edemediğini söyler. Fincan, tek delikli bir katı cisimdir; bu delik, sapının deliğidir. Fincanı yumuşak kilden yapın ve haznesini sapın içine doğru bastırın; fincan katı bir halkaya dönüşür. @fig:htpy-opening içindeki resim dört aşamayı gösteriyor. Şaka homeomorfizmayla ilgilidir, ama bu bölüm daha zayıf bir soru sorar. Uzayın bükülmesine ek olarak sıkıştırılmasına ve kalınlaştırılmasına da izin veririz. O zaman çok daha fazla uzay birbirine benzer. Katı bir halka, içindeki çembere büzülür. Bir disk de merkezine büzülür. Bu tür bir deformasyon farkıyla aynı olan iki uzayın homotopi tipi aynıdır.

::: figure fig:htpy-opening {fig=g5-htpy-opening width=0.95}
Dört aşamada çöreğe dönüşen bir kahve fincanı, dikey bir kesitte. (a) Haznesi ve sapıyla fincan. (b) Hazne daha alçak ve daha geniş. (c) Hazne artık sapın yanında düz bir disk. (d) Disk sapın içine girmiş ve cisim bir halka. Her aşama bir sonrakine homeomorftur ve halka, içine çizilen çembere büzülür.
:::

Bu bölümün sorusu, iki uzayın homotopi tipinin aynı olup olmadığına nasıl karar verileceği ve aynı olmadığının nasıl görüleceğidir. Kısım 1.1 soruyu büyük harfler için sorar ve cilt boyunca geri gelen altı uzayı hatırlatır. Kısım 1.2 ile 1.5 arası araçları kurar: dönüşümlerin homotopi sınıfları, homotopi denklikleri, deformasyon retraksiyonları, silindirler ve koniler. Kısım 1.6, büzülebilir bir alt uzayın çökertilmesini bir homotopi denkliğine çevirir; bununla bir çizge, çemberlerin bir kama toplamına dönüşür. Kısım 1.7 sonlu uzayları ele alır; orada kısa bir program soruya karar verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- homotopileri ve deformasyon retraksiyonlarını formüllerle yazmak ve bunların bölüm uzayları üzerindeki sürekliliğini kontrol etmek;
- büyük harflerin, delinmiş düzlemin, Möbius şeridinin, delinmiş simidin ve sonlu bir çizgenin homotopi tipine karar vermek;
- dönüşüm silindirlerini, konileri, süspansiyonları ve homotopi genişleme özelliğini kullanmak;
- sonlu bir $T_0$ uzayını elle ve Go paketi `finitespace` ile çekirdeğine indirgemek ve iki sonlu uzayın aynı homotopi tipine sahip olup olmadığına karar vermek.

## Ön koşullar

G1'den [[quotient-topology|bölüm uzaylarına]] ve bir bölüm uzayından çıkan dönüşümler için teste (@thm:spq-quotient-universal, @prop:spq-closed-surjection), [[wedge-sum|kama toplamlarına]] ve [[adjunction-space|yapıştırma uzaylarına]] (@def:spq-wedge, @def:spq-adjunction), ayrıca çembere ve kürelere (@prop:spq-circle, @prop:tcpt-sphere) ihtiyacınız var. Ayrıca [[top-compact-space|kompakt]] uzaylara, [[hausdorff-space|Hausdorff uzaylarına]] ve tüp lemmasına (@thm:tcpt-homeomorphism, @thm:tcpt-tube), yol bağlantılı uzaylara, [[path-component|yol bileşenlerine]] ve tarak uzayına (@def:tcon-path-connected, @def:tcon-path-component, @prop:tcon-comb), ayrıca [[homotopy|homotopilere]] ve üstel yasaya (@def:fsp-homotopy, @thm:fsp-exponential-law) de ihtiyacınız var. Kısım 1.7, [[t0-space|$T_0$ uzaylarını]] (@def:sax-t0) ve F1'in [[partial-order|kısmi sıralamalarını]] ve [[hasse-diagram|Hasse diyagramlarını]] kullanır. N3'ten yolları (@def:mcon-path) ve Lebesgue sayısı lemmasını (@thm:cpt-lebesgue-number) bilmeniz gerekir.
