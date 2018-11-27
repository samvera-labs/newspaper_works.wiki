`NewspaperWorks::Data::WorkDerivatives.data` has been (as of Nov. 2018) using binary mode (`'rb'`) for reading the text derivatives to make tests pass (comparing known file size in bytes to string size).  However, this is a bit short-sighted, because `'rb'` mode reads bytes without any encoding, and there is an alternative way to get the byte count for a string in Ruby:

```ruby
irb(main):001:0> File.open('5-txt.txt', 'rb:UTF-8').read.size
=> 1063
irb(main):002:0> File.open('5-txt.txt', 'rb:UTF-8').read.bytes.size
=> 1088
```
_Our tests should use `String.bytes.size`, instead of `String.size`_.

### Reading files — modes and encodings

**No mode specified, no encoding specified:**
```ruby
irb(main):001:0> f2 = File.open('5-txt.txt').read
=> "PEHNSYWAHIA _ RESERVES. Career of These Veterans from Cold Harbor to Appomattox. Organizations Which Did Gallant Service—Led by Good one”; Dis- cipline and ‘anery Snved Them bum Annihilation on Bud-Fought Fields—Memorable Combat: _ ._ I! I. E WI. 00. G. noun PI. The dhision known as the Penusylrnnin kernels which had among imolﬁnus during 0M (its! yur of its sen-ice such distinguished ”Idiom u Meade. Reynolds, Old Ind Sey- mour, ﬁnished in history )1): 30, um, I! Bethesda Chard]. The men who Md not n—enlist-d wan ham Ind tbs nmnining lumen“ of these ngimenll were organized Into um \\‘etmn regiments, nnmbeml 19w: Ind 1815!, who and W Vcnmn Roi-nu,‘ with In nun-gnu at about l,l29 adieu 3nd m. the former under the omnnund of OoL W. IL Hnnnhorne. formal] of the 13m Re~ m; the lam under Col James Carl, of the 6th Rue\"; They wnslitnusd the Third Brig-d; Thild Division, Hm: om; For lune unn 00L Hawthorne wnn nhsent until Inn the my undid rambling, and Ike 1900! In: mum-add by LioIILoCoL Joe» B. Puma, whﬂz Col. (XII wmmlnded [M brig-d: until Aug. 19. 1864."
```
**Mode specified, but no encoding specified:**
```ruby
irb(main):002:0> f2 = File.open('5-txt.txt', 'rb').read
=> "PEHNSYWAHIA _ RESERVES. Career of These Veterans from Cold Harbor to Appomattox. Organizations Which Did Gallant Service\xE2\x80\x94Led by Good one\xE2\x80\x9D; Dis- cipline and \xE2\x80\x98anery Snved Them bum Annihilation on Bud-Fought Fields\xE2\x80\x94Memorable Combat: _ ._ I! I. E WI. 00. G. noun PI. The dhision known as the Penusylrnnin kernels which had among imol\xEF\xAC\x81nus during 0M (its! yur of its sen-ice such distinguished \xE2\x80\x9DIdiom u Meade. Reynolds, Old Ind Sey- mour, \xEF\xAC\x81nished in history )1): 30, um, I! Bethesda Chard]. The men who Md not n\xE2\x80\x94enlist-d wan ham Ind tbs nmnining lumen\xE2\x80\x9C of these ngimenll were organized Into um \\\xE2\x80\x98etmn regiments, nnmbeml 19w: Ind 1815!, who and W Vcnmn Roi-nu,\xE2\x80\x98 with In nun-gnu at about l,l29 adieu 3nd m. the former under the omnnund of OoL W. IL Hnnnhorne. formal] of the 13m Re~ m; the lam under Col James Carl, of the 6th Rue\"; They wnslitnusd the Third Brig-d; Thild Division, Hm: om; For lune unn 00L Hawthorne wnn nhsent until Inn the my undid rambling, and Ike 1900! In: mum-add by LioIILoCoL Joe\xC2\xBB B. Puma, wh\xEF\xAC\x82z Col. (XII wmmlnded [M brig-d: until Aug. 19. 1864."
```

* _We want to use this as default, but probably not for text files._

**Mode and encoding specified:**
```ruby
irb(main):003:0> f = File.open('5-txt.txt', 'rb:UTF-8').read
=> "PEHNSYWAHIA _ RESERVES. Career of These Veterans from Cold Harbor to Appomattox. Organizations Which Did Gallant Service—Led by Good one”; Dis- cipline and ‘anery Snved Them bum Annihilation on Bud-Fought Fields—Memorable Combat: _ ._ I! I. E WI. 00. G. noun PI. The dhision known as the Penusylrnnin kernels which had among imolﬁnus during 0M (its! yur of its sen-ice such distinguished ”Idiom u Meade. Reynolds, Old Ind Sey- mour, ﬁnished in history )1): 30, um, I! Bethesda Chard]. The men who Md not n—enlist-d wan ham Ind tbs nmnining lumen“ of these ngimenll were organized Into um \\‘etmn regiments, nnmbeml 19w: Ind 1815!, who and W Vcnmn Roi-nu,‘ with In nun-gnu at about l,l29 adieu 3nd m. the former under the omnnund of OoL W. IL Hnnnhorne. formal] of the 13m Re~ m; the lam under Col James Carl, of the 6th Rue\"; They wnslitnusd the Third Brig-d; Thild Division, Hm: om; For lune unn 00L Hawthorne wnn nhsent until Inn the my undid rambling, and Ike 1900! In: mum-add by LioIILoCoL Joe» B. Puma, whﬂz Col. (XII wmmlnded [M brig-d: until Aug. 19. 1864."
```

* _We want to use this for text files._
