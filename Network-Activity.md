# Network Activity

The modified Google Maps client appears to be requesting these files.

**Every link uses the https protocol.**

* `www.google.com/maps/_/js/k=maps.m.en.{$vars[0]}.O/m={some long string here}/rt=j/d=0/rs={$vars[1]}/t=zcms`
  (JavaScript, 3 different requests)
* `www.google.com/icon/name=icons/spotlight/spotlight-poi.png&scale=2`
  (404 Error)
* `www.google.com/images/branding/mapslogo/1x/googlelogo_light_62x24_with_2_stroke_color_66x26dp.png`
  (No content; possible image?)
* `www.google.com/images/branding/mapslogo/1x/googlelogo_62x24_with_2_stroke_color_66x26dp.png`
  (No content; possible image?)
* `kh.google.com/rt/earth/PlanetoidMetadata`
  (Base64 string?)
* `kh.google.com/rt/earth/NodeData/pb=!1m2!{something here}!4b0`
  (Protobuf response; decode using protoc command)
* `kh.google.com/rt/earth/BulkMetadata/pb=!1m2!{something here}!2u554`
  (Unknown)
