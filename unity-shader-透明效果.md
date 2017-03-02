
## 两种透明模式：
1.透明度测试，2.透明度混合  
透明度测试不能实现半透，只会删除一些片元，看上去像镂空一些面

## 渲染顺序：  
"Queue"标签。定义渲染顺序 越小越先被渲染。  
预制的值为  

Queue | 索引 | 描述
---|--- | ---
Background | 1000 | 通常用这个队列渲染需要绘制在背景上的物体
Geometry | 2000 | 默认值；大部分物体在这个队列。不透明的物体也在这里  
接上 |   |  这个队列内部的物体的渲染顺序会有进一步的优化
AlphaTest | 2450 | 需要透明度测试物体使用的队列
Transparent | 3000 | 在Geometry和AlphaTest渲染后，再从后往前渲染。透明度混合物体都该用
Overlay | 4000 | 实现叠加效果[如镜头光晕]。任何需要最后渲染的，用这个。
自定义| x | 用户可以定义任意值，比如"Queue"="Geometry+10"  


```
//需要半透
SubShader {
	Tags {"Queue"="Transparent" "IgnoreProjector"="True" "RenderType"="Transparent"}
	Pass {
		ZWrite Off  //关闭深度测试
        ……
    }
}

//透明度测试
Tags {"Queue"="AlphaTest" "IgnoreProjector"="True" "RenderType"="TransparentCutout"}
```
  
题外话：  
"IgnoreProjector"，值为"true"时，表示不接受Projector组件的投影。

RenderType包括：


RenderType | 使用
---|---
Opaque | 绝大部分不透明的物体都使用这个
Transparent | 绝大部分透明的物体、包括粒子特效都使用这个
TransparentCutout | 蒙皮透明着色器
Background | 天空盒都使用这个
Overlay | GUI、镜头光晕都使用这个

- 用户也可以定义任意自己的RenderType这个标签所取的值。
- unity官网[https://docs.unity3d.com/Manual/SL-ShaderReplacement.html](https://docs.unity3d.com/Manual/SL-ShaderReplacement.html)

## 透明度测试
没什么好讲的，根据条件(比如texcolor.a是否>参数)调用 clip() discard()丢弃片元
![image](http://static.zybuluo.com/candycat/w3n0yyn3rfwc0wv4dw7i02d2/alpha_test.png)

## 透明度混合
书中讲了3种方法，实现了三种效果：  
#### 1. 单面的半透明[虽然有透明效果，但是未显示背面颜色]
![image](http://static.zybuluo.com/candycat/0voinls84at3n3mg77a13tdu/alpha_blend.png)

模型交叉时会出错  
![image](http://static.zybuluo.com/candycat/4thev7v5xczq02bz824witrf/transparent_order_wrong.png)

#### 2. 开启深度写入的单面半透明[模型交叉时，摄像机后方的被遮蔽]；
![image](http://static.zybuluo.com/candycat/1vknx9ilky82q0kmqnxns8aj/alpha_blend_zwrite.png)

#### 3. 双面渲染的透明[解决单面的半透明看不到底下颜色的问题]  
![image](http://static.zybuluo.com/candycat/4tq24631e9aug7xswikf9awc/alpha_blend_both_sided.png)

## 重要命令：Blend
在解释代码前需要了解此命令
[https://docs.unity3d.com/Manual/SL-Blend.html](https://docs.unity3d.com/Manual/SL-Blend.html/)

注释：SrcColor 为片元颜色，DstColor为目标颜色[已在颜色缓存的颜色]  

语义 | 描述
---|---
Blend Off | 关混合
Blend SrcFactor DstFactor | 设置混合因子 OutputColor = SrcFactor * SrcColor + DstFactor * DstColor
Blend SrcFactor DstFactor, srcFactorA DstFactorA | 几乎同上[公式见下]，只是增加因子，分离了color.rgb与color.a
接 | Out.rgb = SrcFactor * SrcColor.rgb + DstFactor * DstColor.rgb  
接 | Out.a = SrcFactorA * SrcColor.a + DstFactorA * DstColor.a  
BlendOp BlendOperation | 颜色混合操作不仅有相加，而可以用其他的操作

常用blend叠加因子
```
Blend SrcAlpha OneMinusSrcAlpha        //alpha blending
Blend One OneMinusSrcAlpha             //premultiplied alpha blending
Blend One One                          //additive
Blend SrcAlpha One                     //additive blending
Blend OneMinusDstColor One             //soft additive
Blend DstColor    Zero                 //multiplicative
Blend DstColor SrcColor                //2x multiplicative
Blend Zero SrcAlpha                    //multiplicative blending for attenuation by the fragment's alpha

```


BlendOperation | 描述
---|---
Add |	Add source and destination together.
Sub |	Subtract destination from source.
RevSub |	Subtract source from destination.
Min |	Use the smaller of source and destination.
Max |	Use the larger of source and destination.


## 实现原理解析
#### 1. 单面渲染
关闭ZWrite，根据Output = SrcAlpha * SrcColor + (1-SrcAlpha) * DstColor 计算颜色。  
计算颜色与之前计算光不同的是，此处color.a为材质上此像素的a，乘以输入的透明度放大系数。  
但是由于ZWrite的关闭，有些交叉的模型会出现显示错误
```
Tags {"Queue"="Transparent" "IgnoreProjector"="True" "RenderType"="Transparent"}
Pass {
    Tags { "LightMode"="ForwardBase" }

    ZWrite Off
    Blend SrcAlpha OneMinusSrcAlpha
    
    ……
    
    fixed4 frag(v2f i) : SV_Target {
        ……
        return fixed4(ambient + diffuse, texColor.a * _AlphaScale);
    }
}
```

#### 2. 开启深度写入
上者说到显示有错，修改方案为：使用两个Pass，第一个参数开启ZWrite，让其对深度排序，第二个Pass在混合时可以按照之前的深度排序进行透明渲染。  
shader重要修改如下
```
SubShader {
    Tags {"Queue"="Transparent" "IgnoreProjector"="True" "RenderType"="Transparent"}
    
    // Extra pass that renders to depth buffer only
    Pass {
        ZWrite On
        ColorMask 0
    }
    
    Pass {
        Tags { "LightMode"="ForwardBase" }
        
        ZWrite Off
        Blend SrcAlpha OneMinusSrcAlpha
        ……
    }
}
```
#### 3.双面渲染
解决方案为使用两个Pass,一个Pass只渲染背面，第二个只渲染正面，由此保证正面在背面之后渲染。实现方式第一个Pass中Cull Front 第二个Cull Back
交叉的模型仍然会出现问题，但是可以解决单面不显示背面颜色的问题。

然而以上三种方法以及合并深度写入与双面渲染，在两个透明物体有部分重叠的时候，都分别有各自不合理之处，详见：三种透明度混合各自的bug 文档


此处贴出完整的双面的代码
```
Shader "Unity Shaders Book/Chapter 8/Alpha Blend With Both Side" {
	Properties {
		_Color ("Color Tint", Color) = (1, 1, 1, 1)
		_MainTex ("Main Tex", 2D) = "white" {}
		_AlphaScale ("Alpha Scale", Range(0, 1)) = 1
	}
	SubShader {
		Tags {"Queue"="Transparent" "IgnoreProjector"="True" "RenderType"="Transparent"}
		
		Pass {
			Tags { "LightMode"="ForwardBase" }
			
			// First pass renders only back faces 
			Cull Front
			
			ZWrite Off
			Blend SrcAlpha OneMinusSrcAlpha
			
			CGPROGRAM
			
			#pragma vertex vert
			#pragma fragment frag
			
			#include "Lighting.cginc"
			
			fixed4 _Color;
			sampler2D _MainTex;
			float4 _MainTex_ST;
			fixed _AlphaScale;
			
			struct a2v {
				float4 vertex : POSITION;
				float3 normal : NORMAL;
				float4 texcoord : TEXCOORD0;
			};
			
			struct v2f {
				float4 pos : SV_POSITION;
				float3 worldNormal : TEXCOORD0;
				float3 worldPos : TEXCOORD1;
				float2 uv : TEXCOORD2;
			};
			
			v2f vert(a2v v) {
				v2f o;
				o.pos = mul(UNITY_MATRIX_MVP, v.vertex);
				
				o.worldNormal = UnityObjectToWorldNormal(v.normal);
				
				o.worldPos = mul(_Object2World, v.vertex).xyz;
				
				o.uv = TRANSFORM_TEX(v.texcoord, _MainTex);
				
				return o;
			}
			
			fixed4 frag(v2f i) : SV_Target {
				fixed3 worldNormal = normalize(i.worldNormal);
				fixed3 worldLightDir = normalize(UnityWorldSpaceLightDir(i.worldPos));
				
				fixed4 texColor = tex2D(_MainTex, i.uv);
				
				fixed3 albedo = texColor.rgb * _Color.rgb;
				
				fixed3 ambient = UNITY_LIGHTMODEL_AMBIENT.xyz * albedo;
				
				fixed3 diffuse = _LightColor0.rgb * albedo * max(0, dot(worldNormal, worldLightDir));
				
				return fixed4(ambient + diffuse, texColor.a * _AlphaScale);
			}
			
			ENDCG
		}
		
		Pass {
			Tags { "LightMode"="ForwardBase" }
			
			// Second pass renders only front faces 
			Cull Back
			
			ZWrite Off
			Blend SrcAlpha OneMinusSrcAlpha
			
			CGPROGRAM
			
			#pragma vertex vert
			#pragma fragment frag
			
			#include "Lighting.cginc"
			
			fixed4 _Color;
			sampler2D _MainTex;
			float4 _MainTex_ST;
			fixed _AlphaScale;
			
			struct a2v {
				float4 vertex : POSITION;
				float3 normal : NORMAL;
				float4 texcoord : TEXCOORD0;
			};
			
			struct v2f {
				float4 pos : SV_POSITION;
				float3 worldNormal : TEXCOORD0;
				float3 worldPos : TEXCOORD1;
				float2 uv : TEXCOORD2;
			};
			
			v2f vert(a2v v) {
				v2f o;
				o.pos = mul(UNITY_MATRIX_MVP, v.vertex);
				
				o.worldNormal = UnityObjectToWorldNormal(v.normal);
				
				o.worldPos = mul(_Object2World, v.vertex).xyz;
				
				o.uv = TRANSFORM_TEX(v.texcoord, _MainTex);
				
				return o;
			}
			
			fixed4 frag(v2f i) : SV_Target {
				fixed3 worldNormal = normalize(i.worldNormal);
				fixed3 worldLightDir = normalize(UnityWorldSpaceLightDir(i.worldPos));
				
				fixed4 texColor = tex2D(_MainTex, i.uv);
				
				fixed3 albedo = texColor.rgb * _Color.rgb;
				
				fixed3 ambient = UNITY_LIGHTMODEL_AMBIENT.xyz * albedo;
				
				fixed3 diffuse = _LightColor0.rgb * albedo * max(0, dot(worldNormal, worldLightDir));
				
				return fixed4(ambient + diffuse, texColor.a * _AlphaScale);
			}
			
			ENDCG
		}
	} 
	FallBack "Transparent/VertexLit"
}

```
