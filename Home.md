Welcome to the gm wiki!

学习笔记:
shader,mesh,spriteBath 关系

shader 是GPU程序,mesh 简化三角形,材质,定点,颜色,法线的创建.mesh 将这些变量传人shader,进行渲染.
然而有些变量在某些游戏下,并不是必须的,比如2D游戏.
而spriteBath就是专门处理2D游戏画画而存在的,他只接受颜色和材质两个变量(详见createDefaultShader).绑定材质
所以spriteBath只是其中一个方便的工具类,你也可以自己设定DefaultShader完成一些特殊效果.
其他类似的工具类有:ShapeRenderer PolygonSpriteBatch,ImmediateModeRenderer.
这些工具类都是为了简化shader,mesh的操作