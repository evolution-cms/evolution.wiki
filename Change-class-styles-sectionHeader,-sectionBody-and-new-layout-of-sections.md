Added new classes **tab-header**, **tab-body**, **tab-section**,  to replace the old sectionHeader, sectionBody.
At the moment, you can use any classes.

example 1 **tab-section**:
```htm
<div class="tab-page">
    <div class="tab-body">
        <div class="tab-section">
            <div class="tab-header">

            </div>
            <div class="tab-body">

            </div>
        </div>
    </div>
</div>
```
![image](https://user-images.githubusercontent.com/4653189/28997307-d76f88d6-7a19-11e7-8b2d-619d9ae88123.png)


example 2 some section
```htm
<div class="tab-page">
    <!--first section-->
    <div class="tab-section">
        <div class="tab-header">

        </div>
        <div class="tab-body">

        </div>
    </div>
    <!--end first section-->

    <!--second section-->
    <div class="tab-section">
        <div class="tab-header">

        </div>
        <div class="tab-body">

        </div>
    </div>
    <!--end second section-->
</div>
```
![image](https://user-images.githubusercontent.com/4653189/28997330-9b0878ca-7a1a-11e7-92f3-2899ef8c8a48.png)


example 3 (If necessary, I will add call **evo.collapse** in header.php):
```htm
<div class="tab-page">
    <div class="tab-body">
        <div class="tab-header" data-toggle="collapse">
            
        </div>
        <div class="tab-body">
            
        </div>
    </div>
</div>
```
![image](https://user-images.githubusercontent.com/4653189/28997366-1b1ef228-7a1b-11e7-93d7-086e17a6c87d.png)

example 4
```htm
<div class="tab-page">
    <div class="tab-body">
        <div class="tab-section">
            <div class="tab-header" data-toggle="collapse">

            </div>
            <div class="tab-body">

            </div>
        </div>
    </div>
</div>
```
![image](https://user-images.githubusercontent.com/4653189/28997379-5a24f710-7a1b-11e7-9f5b-abd7027fa6ac.png)


**So it will be wrong** !
Class **sectionBody** should not be outside
```htm
<div class="sectionBody">
    <div class="tab-pane">
        <div class="tab-page">
            <div class="tab-header">

            </div>
            <div class="tab-body">

            </div>
        </div>
    </div>
</div>
```

**That's right**
```htm
<div class="tab-pane">
    <div class="tab-page">
        
        <div class="tab-body">
            <!--section-->
            <div class="tab-header">

            </div>
            <div class="tab-body">

            </div>
            <!--end section-->
        </div>
        
        <!--section-->
        <div class="tab-header">

        </div>
        <div class="tab-body">

        </div>
        <!--end section-->
    </div>
</div>
```
https://github.com/evolution-cms/evolution/commit/9072e966103c900edd6be481f1a3725f4cfc5fdc