### **Setting up graphics in RV:C**

Creating graphics is similar to bodyaddons in HAR.

The first node you need is:
```xml
 <RimValiCore.RVR.RenderableDef>
    <defName>YourDefName</defName>
    
    <!--This is part of your race. We'll talk about them soon-->
    <useColorSet>someString</useColorSet>
 </RimValiCore.RVR.RenderableDef>

```

Next, we need to add textures to it to make it look like anything.
There are several nodes that can help out here.

First is the texture node:
```xml
 <RimValiCore.RVR.RenderableDef>
    <defName>YourDefName</defName>
    <textures>
        <li>
          <tex>your/tex/path</tex>
           <!--If you want gendered textures-->
          <femaleTex>your/tex_female/path</femaleTex>
       </li>
    </textures>
 </RimValiCore.RVR.RenderableDef>
```
All textures are in a list as well, meaning you can use variants.

There are three other versions of this node:
```xml
<RimValiCore.RVR.RenderableDef>
    <defName>YourDefName</defName>


     <!-- Used for textures unique to a backstory -->
     <backstoryTextures>
      <li>
         <backstoryTitle>your backstory title</backstoryTitle>
         <tex>your/tex/path</tex>
         <femaleTex>your/tex_female/path</femaleTex>
      </li>
    </backstoryTextures>

    <!--Used for textures based on health effect. Overrides backstory texture, if the hediff is added-->
    <hediffStoryTextures>
      <li>
         <hediff>YourHediffDef</hediff>
         <tex>your/tex/path</tex>
         <femaleTex>your/tex_female/path</femaleTex>
      </li>
    </hediffStoryTextures>
    
    <!--Used when a backstory and hediff are added. Overrides everything else.-->
    <hediffStoryTextures>
       <li>
         <hediff>YourHediffDef</hediff>
         <backstoryTitle>your backstory title</backstoryTitle>
         <tex>your/tex/path</tex>
         <femaleTex>your/tex_female/path</femaleTex>
      </li>
    </hediffStoryTextures>
   
 </RimValiCore.RVR.RenderableDef>
```
After textures, we have directional offseting. The required ones are east, north, and south.

```xml
 <RimValiCore.RVR.RenderableDef>
    <defName>YourDefName</defName>
    
    <!--This is part of your race. We'll talk about them soon-->
    <useColorSet>someString</useColorSet>

    <!--You would have texture nodes here as well, I'm excluding them to focus on this.-->
    <!--The parameters are all the same for each one, so I will just do east.-->
    <east>
      <!--A vector 2, this determines where it is drawn. Defaults to 0.0,0.0-->
      <position>(0,0)</position>


      <!--Another vector 2, this node determines the size. Defaults to 1.0,1.0-->
      <size>(1,1)</size>

      <!--Layer determines the layer something is drawn on. 
This is useful when you want something to be under/above another renderable def. 
Defaults to 1, and is an offset of the pawn's layer.-->
      <layer>1</layer>
   </east>
 </RimValiCore.RVR.RenderableDef>
```

We can also determine a few other things for this:
```xml
   <!--You can add a part from your race's body here. If it's removed, the texture won't show.-->
   <bodyPart>yourBodyPartdefName or body part label</bodyPart>
   
    <!--We can contorl if it shows when a pawn is rotted or dessicated. Default is true-->
    <showsIfDessicated>true/false</showsIfDessicated>
    <showsIfRotted>true/false</showsIfRotted>

    <!--Link the texture index to another renderabledef on your race-->
    <linkIndexWithDef>renderableDefDefname</linkIndexWithDef>

    <!--Does the part show in beds? Default is true-->
    <showsInBed>true/false</showsInBed>


   <!--These will eventually be merged into the main texture setup.-->
   <rottingTex>path</rottingTex>
   <dessicatedTex>path</dessicatedTex>
```