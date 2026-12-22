---
title: Galois gruplarını hesaplamak
source: content/A5-galois-theory/10-computing-galois-groups/index.md
source_hash: "255da3a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Temel teorem, cisimler hakkındaki soruları bir grup hakkındaki sorulara dönüştürür. Onu kullanmak için grubu bilmemiz gerekir. $x^3 - 2$ ve $x^4 - 2$ için Bölüm 6 grubu, açık köklerden yola çıkarak elle buldu. Çoğu polinomun kökleri için böyle bir formül yoktur ve başka araçlara ihtiyaç duyarız. Bu bölüm bunlardan üçünü verir.

Birinci araç diskriminanttır. Diskriminant, köklerin farklarının çarpımının karesidir ve taban cisimdedir. Diskriminant, ancak ve ancak grup yalnızca çift permütasyonlar içeriyorsa taban cisimde bir karedir. Kübik bir polinom için bu her şeyi belirler. Dördüncü dereceden bir polinom için ise bir yardımcıya ihtiyaç vardır: kübik rezolvent. Onun kökleri, $\alpha_1\alpha_2 + \alpha_3\alpha_4$ ifadesinin üç değeridir.

İkinci araç, asal modüllerde indirgemedir. $x^5 - 4x + 2$ polinomunu ilk 200 asalın her birinin modülünde çarpanlarına ayırın ve derece örüntülerinin her birinin kaç kez göründüğünü sayın (@fig:cgal-opening). Bu paylar, $S_5$ içindeki devir tiplerinin paylarına yaklaşır. Dedekind teoremi her örüntünün neden grubun bir elemanının devir tipi olduğunu, Chebotarev teoremi ise payları açıklar.

::: figure fig:cgal-opening {fig=a5-cgal-opening width=0.95}
İlk 200 asalın her birinin modülünde $x^5 - 4x + 2$ polinomunun çarpanlarının dereceleri; diskriminantı bölen $p = 2$ dışarıda bırakılmıştır. Dolu çubuklar: 199 asal içinde her örüntünün payı, $1^5$ (beş doğrusal çarpan) örüntüsünden $5$ (indirgenemez) örüntüsüne kadar. Kesikli çubuklar: $S_5$ içinde o devir tipine sahip permütasyonların payı.
:::

Üçüncü araç genel rezolventtir. Köklerin, $S_n$'nin bir $H$ alt grubunun sabit bıraktığı bir polinomu, bir rezolvent polinomu verir. Bu polinomun basit bir rasyonel kökü, grubun $H$'nin bir eşleniği içinde olduğunu söyler. Beşinci dereceden polinomlar için 6. dereceden rezolvent, çözülebilir grupları $A_5$ ve $S_5$'ten ayırır.

Bölüm, bunun tersi olan soruyla biter. Sonlu bir $G$ grubu verilsin. $\mathbb{Q}$ üzerinde grubu $G$ olan bir polinom var mıdır? Bu, ters Galois problemidir. Cevabın her değişmeli grup için evet olduğunu Bölüm 7'deki siklotomik cisimlerle ispatlıyoruz ve bunun ötesinde bilinenleri özetliyoruz.

Bölüm boyunca taban cismin karakteristiği 0'dır ve çoğunlukla $\mathbb{Q}$ cismidir. $n$. dereceden bir $f$ polinomunun $L$ parçalanma cisminde kökleri $\alpha_1, \dots, \alpha_n$'dir ve $G = \operatorname{Gal}(f)$ bu kökler üzerinde, $S_n$'nin bir alt grubu olarak etki eder (@def:ftgt-poly-group). $n$ mertebeli bir devirli grubu $C_n$ ile yazıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir polinomun diskriminantını köklerinden, $f$ ve $f'$ polinomlarının resültantından ya da kübik için verilen formülle hesaplamak;
- indirgenemez bir kübiğin grubunun $A_3$ mü, $S_3$ mü olduğuna karar vermek;
- indirgenemez, dördüncü dereceden bir polinomun grubunun $S_4$, $A_4$, $D_4$, $C_4$ ve $V_4$ arasından hangisi olduğuna kübik rezolvent ve diskriminantla karar vermek;
- $f$ polinomunun asal modüllerdeki çarpanlarından grubun elemanlarını okumak ve bu yolla $G = S_n$ olduğunu ispatlamak;
- çarpan örüntülerinin istatistiğinden grubu tahmin etmek ve bir tahminin neden ispat olmadığını söylemek;
- $S_n$'nin bir alt grubu için rezolvent kurmak ve beşinci dereceden bir polinomun altıncı dereceden rezolventini kullanmak;
- her sonlu değişmeli grubu $\mathbb{Q}$ üzerinde bir Galois grubu olarak gerçeklemek.

## Ön koşullar

Bölüm 6'dan [[galois-group-of-polynomial|polinomun Galois grubunu]], indirgenemez bir polinomun grubunun geçişli olduğunu (@prop:ftgt-transitive) ve temel teoremi (@thm:ftgt-fundamental) bilmeniz gerekir. Bölüm 2'den [[symmetric-polynomial|simetrik polinomları]] (@cor:splf-symmetric-roots) ve [[resultant|resültantı]] (@def:splf-resultant) bilmeniz gerekir. Bölüm 5'ten [[frobenius-automorphism|Frobenius otomorfizmasını]] ve onun bir polinomun kökleri üzerindeki yörüngelerini (@prop:ffld-conjugates), Bölüm 7'den siklotomik cisimleri (@thm:cycl-galois-group) bilmeniz gerekir. A3'ten bir permütasyonun [[cycle-type|devir tipini]] (@def:alt-cycle-type), [[alternating-group|alterne grubu]] (@def:alt-alternating-group), [[dihedral-group|dihedral grubu]] ve [[klein-four-group|Klein dörtlü grubunu]] bilmeniz gerekir. Bölüm 8'den kübiğin çözümünü (@thm:kumm-cubic), Galois ölçütünü (@thm:kumm-criterion) ve $x^5 - 2$ polinomunun grubunu (@prop:kumm-x5-minus-2) bilmeniz gerekir. A3'ten ayrıca Sylow'un üçüncü teoremini (@thm:syl-third), sonlu değişmeli grupların yapısını (@thm:fab-structure) ve $S_n$'nin eşlenik sınıflarını (@thm:alt-conjugacy) bilmeniz gerekir. A4'ten [[reduction-mod-p|bir asala göre indirgemeyi]] (@def:irrt-reduction), Gauss lemmasını (@thm:pring-gauss-lemma) ve @cor:rcrt-f1 sonucunu bilmeniz gerekir.
