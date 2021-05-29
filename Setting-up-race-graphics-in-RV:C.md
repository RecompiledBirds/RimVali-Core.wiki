### **Setting up graphics in RV:C**

Creating graphics is similar to bodyaddons in HAR.

The first node you need is:
```xml
 <RimValiCore.RVR.RenderableDef>
    <defName>YourDefName</defName>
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

We can also determine a few other things for this:
```xml
   <!--You can add a part from your race's body here. If it's removed, the texture won't show.-->
   <bodyPart>yourBodyPartdefName or body part label</bodyPart>

