不管是 UIKit 的 `UILabel` 还是 SpriteKit 的 `SKLabelNode`，都可以通过设置 `attributedText` 来实现字体描边。

和描边有关的三个 AttributeName 分别是：

- NSStrokeColorAttributeName：描边的颜色
- NSStrokeWidthAttributeName：描边的宽度，**注意要用负数，因为是内部描边**

```Objective-C
UILabel* lb = [[UILabel alloc] init];
NSMutableAttributedString* attrStr = [[NSMutableAttributedString alloc] initWithString: @"Hello, world."];
NSMutableDictionary<NSAttributedStringKey, id>* attr = [NSMutableDictionary dictionary];
[attr setObject: UIColor.redColor forKey: NSStrokeColorAttributeName];
[attr setObject: @(-1) forKey: NSStrokeWidthAttributeName];
[attr setObject: UIColor.blackColor forKey: NSForegroundColorAttributeName];
[attr setObject: [UIFont systemFontOfSize: 44] forKey: NSFontAttributeName];
[attrStr addAttributes: attr range: NSMakeRange(0, attrStr.length)];
labelNode.attributedText = attrStr;
```