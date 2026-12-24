---
title: Egzotik küreler
source: content/G9-differential-topology/10-exotic-spheres/index.md
source_hash: "df95b53d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki pürüzsüz manifoldunuz var ve biri size bunların arasında bir homeomorfizma veriyor. Aralarında bir difeomorfizma da bulunmak zorunda mıdır? Eğriler ve yüzeyler için cevap evettir. $7$ boyutlu küre için hayırdır. Topolojinin bütün araçları iki manifoldun aynı olduğunu söylerken, difeomorfizma kadar esnek bir şeyin var olmadığını nasıl ispatlayabilirsiniz? @fig:exot-opening ilk zorluğu gösteriyor.

::: figure fig:exot-opening {fig=g9-exot-opening width=1.0}
İki koordinat ızgarasıyla bir topolojik küre. (a) Alışılmış koordinatlar. (b) Ekvatoru geçerken dönen koordinatlar; dönüşün orada bir köşesi vardır. 2-küre üzerinde bir homeomorfizma bunu onarır. $S^7$ üzerinde hiçbir homeomorfizmanın onaramadığı atlaslar vardır.
:::

İspat bu kitaptaki neredeyse her şeyi kullanır: demetler, iki kritik noktası olan bir Morse fonksiyonu, bir sınır boyunca yapıştırılmış manifoldlar, imza ve h-kobordizm teoremi. Bir olgu dışarıdan gelir: $8$ boyutundaki imza teoremi. Bu teorem, tam sayıların belli bir bileşiminin $7$ ile bölünebildiğini söyler. Milnor'un manifoldları için ise bu bileşim bölünemezdi.

İspattan sonra kaç tane egzotik küre olduğunu soruyoruz. Aynı boyuttaki homotopi küreleri bir grup oluşturur ve $7$ boyutu için bu grubun $28$ elemanı vardır.

Bir sınıfa bağlı olmadan çalışıyorsanız önce @sec:exot-opening ile @sec:exot-invariant arasındaki kısımları (ikisi de dahil) okuyun: bu kısımlar, Pontryagin sınıfları hakkındaki olgular kutusu dışında, egzotik kürelerin var olduğunun tam bir ispatını içerir. @prop:exot-p1-bundle için verilen ispatı başlangıçta atlayabilirsiniz. @sec:exot-plumbing, başka bir manifoldla yapılan ikinci bir ispattır. @sec:exot-group Bölüm 9'u gerektirir ve bekleyebilir; oradaki @lem:exot-sum-cobordism ispatı da bekleyebilir. @sec:exot-table ispatsız bir rapordur ve onu istediğiniz zaman okuyabilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Milnor'un $S^4$ üzerindeki demetlerini kuaterniyonlarla yapıştırmak ve homolojilerini hesaplamak;
- böyle bir manifoldun $S^7$'ye homeomorf olduğunu açık olarak verilen bir fonksiyonla göstermek;
- imza teoreminin $S^7$'ye bir difeomorfizmayı nasıl dışladığını açıklamak ve sayıyı mod $7$ hesaplamak;
- disk demetlerini bir ağaç boyunca borulamak ve sınırın homolojisini bir matristen okumak;
- homotopi kürelerini toplamak ve bunların bir grup oluşturduğunu ispatlamak;
- bir homotopi küresini, boyutu bir eksik olan bir kürenin difeomorfizmasıyla betimlemek;
- bu grupların mertebelerinin tablosunu okumak ve Bernoulli sayılarından gelen kısmı hesaplamak;
- küreler üzerindeki pürüzsüz yapılar hakkında neyin bilindiğini ve neyin çözülmemiş olduğunu söylemek.

## Ön koşullar

Bölüm 9'dan homotopi küreleri ve h-kobordizmler gerekir (@def:hcob-homotopy-sphere, @prop:hcob-homology-form, @thm:hcob-poincare, @cor:hcob-diffeomorphic). Bölüm 8'den, orada ifade edildiği biçimiyle imza teoremi gerekir (@eq:cobd-l-genus). Bölüm 7'den kulplar (@lem:hndl-side), dual ayrışım (@prop:hndl-dual), sınırı olan bir manifoldun kesişim formu (@def:hndl-form-boundary, @prop:hndl-radical) ve $E_8$ matrisi (@ex:hndl-e8) gerekir. Bölüm 6'dan Reeb teoremi gerekir (@thm:mrse-reeb). Bölüm 5'ten yapıştırma ve disk teoremi (@prop:tubn-gluing, @thm:tubn-disc) ile bağlantılı toplamlar (@thm:tubn-connected-sum) gerekir. Bölüm 4'ten Euler sayıları gerekir (@def:oint-euler-number). G5'ten çarpımlar ve dualite ile birlikte kohomoloji (@thm:cup-kunneth, @thm:pdual-duality) ve Mayer-Vietoris dizisi (@thm:exc-mayer-vietoris) gerekir. G4'ten, yapıştırma dönüşümlerinden elde edilen vektör demetleri gerekir (@thm:vbd-cocycle).
