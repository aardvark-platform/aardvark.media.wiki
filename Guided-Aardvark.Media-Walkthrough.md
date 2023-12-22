# Introduction

* What is aardvark media?
  * Aardvark.Media is a functional programming interface to build applications without additional complexity (boilerplate) for handling change, i.e. synchronizing data and it's visual representations, while providing high performance adaptive 3D rendering (via Aardvark.Rendering) and incremental HTML generation (similar to react).
* What does it do?
  * It tames complexity by enforcing the unidirectional data flow paradigm on programmers. This architecture known as the ELM architecture (model/update/view) allowing them to build large complex apps from smaller apps through composition, while each app can be tested independently. Several optimization mechanisms in the background are employed to let programmers focus on actual functionality instead of performance details leading to cleaner, conciser, more robust, and scalable code.
  * Aardvark.Media offers a seamless combination of HTML GUI elements and 3D real-time rendering nodes which are inherently consistent with the data model. Changes to the data result in incremental changes of the DOM tree and the 3D scene graph, i.e. only relevant parts are updated.
* What it doesn't do?
  * It does not redeem programmers from thinking ;) ... but you typically have to reason about a problem once, solve it and it stays that way.
  * It is not a rendering engine offering a complete set of built-in features, such as collision detection, tone mapping, or 3D transform controls. However, we provide a programming environment and paradigm which allows you to build such components in a robust and concise way helping you to enrich the Aardvark ecosystem.

## Functional Programming and F#

All components of the Aardvark ecosystem are mainly programmed in F#, a functional programming language. Hence, it is often said one has to 'unlearn' imperative programming styles and object-oriented thinking. [F# for Fun and Profit](https://fsharpforfunandprofit.com/) gives a great and complete overview of F# and also elaborates on [why](https://fsharpforfunandprofit.com/why-use-fsharp/) to use it. This is not about learning a new language, this is about evolving a new way to think, a new way to approach problems, and only ultimately expressing this in a new programming language.

Good starting points are the following two talks [functional design principles](https://fsharpforfunandprofit.com/fppatterns/) and [a functional approach to domain driven design](https://fsharpforfunandprofit.com/ddd/). After getting an idea about the functional paradigms you can dive more into the syntax and language functions covered in the written series.

For programming web-based GUI elements within the Aardvark platform, it is important to know your way around web technologies, such as, HTML, CSS, SVG, and JavaScript. There is no really useful complete tutorial resource for our needs, so we will explain these parts by example in later sections. For most of our visible UI parts we found [Semantic UI](https://semantic-ui.com/) very useful, but you could use any other UI library together with Aardvark.Media.

## Unidirectional Data Flow

### ELM architecture
![ELM Architecture](https://image.ibb.co/jvYbzQ/architecture_ELM.png)

The execution model of every App in Aardvark.Media follows the same pattern of unidirectional data flow, known as the ELM architecture (see [ELM](https://guide.elm-lang.org/architecture/)). It is most natural to start with the **Model**, which shall hold our data. The **View** describes how this data is visualized. In Aardvark.Media this is either a DomNode (part of an HTML page) or a SceneGraph node for 3D real-time rendering. The user can interact with what the view produces, e.g. clicking on a button or picking a 3D object, which in turn can generate **Actions**. These actions strive to change our data, e.g. the color of an object the user selects in a colorpicker. The **Update** logic specifies how these actions change our data and generate a new model (immutable data). What we call an App is simply a combination of **Model-Update-View** and its **Actions**.

### Composition
![ELM Architecture](http://image.ibb.co/djsKKQ/nested.png)

Apps exist at different **granularities**. There is an app for a numeric data field while a whole project is also just and app. Larger, more complex apps are simply **composed** together from smaller apps. It is quite natural that complex model types consist of more primitive model types and ultimately primitive datatypes on the lowest level. In later sections we will see how views, actions and update functions can easily be composed together to build powerful and maintainable apps.

## Getting started

If you have not done it already for some other Aardvark tutorial, just perform the following steps. 

```
> git clone https://github.com/aardvarkplatform/aardvark.docs.git
> cd aardvark.docs
> build
```

Then just open `src\aardvark.docs.sln` with visual studio. The demos discussed in the following chapters [Learning Aardvark.Media #1](Learning-Aardvark.Media-%231), [Learning Aardvark.Media #2](Learning-Aardvark.Media-%232), and [Learning Aardvark.Media #3](Learning-Aardvark.Media-%233) can be found in the ModelUpdateView project. If you want to start your own Aardvark project or Aardvark.Media project just clone our [template](https://github.com/aardvark-platform/template)...

```
> git clone https://github.com/aardvark-platform/template.git
> cd template
> build
```
... and follow the instructions in the command window. Please be sure to push modifications into your own repo ;)

# Chapter 1

For an overview and setup guide to Aardvark.Media please refer to [Aardvark.Media Getting Started](https://github.com/aardvark-platform/aardvark.docs/wiki/Aardvark.Media)

## 'Model-Update-View': Apps in Aardvark.Media

The following example shall lead us through all topics relevant to building powerful apps in Aardvark.Media combining 3D graphics and a web-based GUI in a **declarative and functional** way. We will render a couple of 3D objects and transform them with controls we write from scratch. We demonstrate how the Model-Update-View paradigma works for generating **GUI and 3D views** and how to build powerful apps by **composition**. In the later chapters we we will demonstrate how our **incremental evaluation system and its adaptive data structures** handle change and are essential to tame complexity in larger apps.

### Building a Numeric Control
First, we will build a numeric control, which lets users increment and decrement a float value. We will approach this problem in the sequence of Model-Update-View, starting with the model. 

We simply build a record type holding our float value. For future use, we also attribute it with `ModelType`.

```fsharp
[<ModelType>]
type Model = { value : float }
```

Specifying update is a two-fold effort of first defining actions of what does our app do to the model ...

```fsharp
type Action = 
| Increment
| Decrement
```

... and second of defining how do these actions affect our model.

```fsharp
let update (m : Model) (a : Action) =
    match a with 
    | Increment -> { m with value = m.value + 0.1 }
    | Decrement -> { m with value = m.value - 0.1 }
```

The typical signature of update is `Model -> Action -> Model`, taking the current model and an action and returning an updated version of our model. Although, actions can in principle come from anywhere our actions for now will originate from our app's UI, which we specify in the view function. Consequently, the view function defines how our model is visualized and how the users can manipulate the model via UI elements.

First, we create two buttons , one for incrementing and one for decrementing  our model's value.

```fsharp
button [clazz "ui button"; onClick (fun _ -> Increment)] [text "+"]
button [clazz "ui button"; onClick (fun _ -> Decrement)] [text "-"]
```

Besides the architecture of ELM we were also inspired by ELM's way of constructing DOM (Document Object Model) elements, such as divs, buttons, and unordered lists. This allows us to emit HTML code for our views directly from F# code. The code above roughly equivalents to:

```html
<button class="ui button" onClick=Increment()>+</button>
<button class="ui button" onClick=Decrement()>-</button>
```
You may notice that we write the `class` attribute as `clazz`. This is not because we are the cool kids, but naturally `class` is a reserved keyword in F#. Most of the HTML and Aardvark.UI tags are `elems` consisting of an attribute list and a child list, while `voidelems` such as `br` only have attributes. A list of all available tags can be found [here](https://rawgit.com/vrvis/aardvark.media/docs/docs/api/Aardvark.UI/aardvark-ui-static.html). The finished view function, which also contains a visualization for our model, may look like the following:

```fsharp
let view (m : AdaptiveModel) =
    require Html.semui ( 
        body [] (        
            [
                div [] [
                        button [clazz "ui button"; onClick (fun _ -> Increment)] [text "+"]
                        button [clazz "ui button"; onClick (fun _ -> Decrement)] [text "-"]
                        br []
                        text "my value:"
                        br []
                        Incremental.text (m.value |> AVal.map(fun x -> sprintf "%.1f" x))
                    ]
            ]
        )
    )
```
`require Html.semui` enables the emitted HTML code to refer to web resources such as CSS style sheets or JavaScript libraries. In this case we emit a script reference for the UI styling library [Semantic UI](https://semantic-ui.com/). For now we ignore `AdaptiveModel`, `Incremental.text`, and `AVal.map` which will be discussed in the next section.

The final lines of every app are connecting the individual parts:
```fsharp
let app =
    {
        unpersist = Unpersist.instance        //ignore for now
        threads   = fun _ -> ThreadPool.empty //ignore for now
        initial   = { value = 0.0 }
        update    = update
        view      = view
    }

let start() = App.start app
```

...resulting in the following output:

![numeric control output](https://image.ibb.co/f3mH3a/Step1.png)

### Building a Vector Control

Our vector control shall allow us to manipulate XYZ of a 3D vector. Naturally, we want to reuse our previous example and just combine three numeric controls via **composition**. First, we create a composed `VectorModel` by using a record type consisting of individual `NumericModels` for `x`,`y` and `z`. 

```fsharp
[<ModelType>]
type VectorModel = { 
    x : NumericModel
    y : NumericModel
    z : NumericModel
}
```

Our composed app now has a composed model and of course needs a composed action describing what our `VectorControl` can do. If we come across an action in this control either `x`,`y` or `z` is incremented or decremented. However, increment and decrement are already captured in the `NumericControl.Action`, so we don't want to specify that again. Since an action is either an update on `x` or on `y` or on `z` our composed action is the following union type.

```fsharp
type Action = 
| UpdateX of NumericControl.Action
| UpdateY of NumericControl.Action
| UpdateZ of NumericControl.Action
```

Looking at `Model` and `Action`, our `VectorControl` is quite limited, it can't do anything by itself really. Therefore, our update function just simply calls update functions from the `NumericControl`.

```fsharp
let update (m : VectorModel) (a : Action) =
    match a with
    | UpdateX a -> { m with x = NumericControl.update m.x a }
    | UpdateY a -> { m with y = NumericControl.update m.y a }
    | UpdateZ a -> { m with z = NumericControl.update m.z a }
```
The results are handed to the relevant part of our composed model, e.g. the x coordinate. The match on `UpdateX` unpacks the composed action a and we can directly pass a `NumericControl.Action` to update. Update returns a new `NumericModel` which we then use to update the `VectorModel`.

Such pure composition apps are quite frequent, for instance when making a property control consisting of numeric, bool, and string values, or when making a sidebar app consisting of multiple property apps. But more often composing apps add their own actions. In this case we could add `Normalize` and `Reset` to our `VectorControl`.

```fsharp
type Action = 
| UpdateX of NumericControl.Action
| UpdateY of NumericControl.Action
| UpdateZ of NumericControl.Action
| Normalize
| Reset

let update (m : VectorModel) (a : Action) =
    match a with
    | UpdateX a -> { m with x = NumericControl.update m.x a }
    | UpdateY a -> { m with y = NumericControl.update m.y a }
    | UpdateZ a -> { m with z = NumericControl.update m.z a }
    | Normalize -> 
        let v = V3d(m.x.value,m.y.value,m.z.value)
        v.Normalized |> toVectorModel                                
    | Reset -> VectorModel.initial
```

Before starting with the view, we will adapt the viewing code of the `NumericControl` a bit. In the way we programmed it above it is not very suitable to be stacked together into a `VectorControl`. That being said, a composing app is responsible for how the composed parts should be viewed together.

```fsharp
let view' (m : AdaptiveNumericModel) =
    require Html.semui (         
        table [][ 
            tr[] [
                td[] [a [clazz "ui label circular Big"] [Incremental.text (m.value |> Mod.map(fun x -> " " + x.ToString()))]]
                td[] [
                    button [clazz "ui icon button"; onClick (fun _ -> Increment)] [text "+"]
                    button [clazz "ui icon button"; onClick (fun _ -> Decrement)] [text "-"]                                        
                ]
            ]
        ]        
    )
```
This is our updated view function view', which uses an HTML table to align things more neatly. The result looks like this: 

![improved numeric control](https://image.ibb.co/gXKwG5/Step1_impr.png)

Our `VectorControl`'s view function should now call the individual `NumericControl` view functions and put them in a nice table layout.

```fsharp
let view (m : AdaptiveVectorModel) =
    require Html.semui (             
        div[][
            table [] [
                tr[][
                    td[][a [clazz "ui label circular Big"][text "X:"]]
                    td[][NumericControl.view' m.x |> UI.map UpdateX]
                ]
                tr[][
                    td[][a [clazz "ui label circular Big"][text "Y:"]]
                    td[][NumericControl.view' m.y |> UI.map UpdateY]
                ]
                tr[][
                    td[][a [clazz "ui label circular Big"][text "Z:"]]
                    td[][NumericControl.view' m.z |> UI.map UpdateZ]
                ]              
                tr[][
                    td[attribute "colspan" "2"][
                        div[clazz "ui buttons small"][
                            button [clazz "ui button"; onClick (fun _ -> Normalize)] [text "Norm"]
                            button [clazz "ui button"; onClick (fun _ -> Reset)] [text "Reset"]
                        ]
                    ]
                ]
            ]               
        ]
    )
```
Everything looks quite familiar, except for UI.map. The view function of the `VectorControl` is supposed to return `DomNode<Action>`, while `NumericControl.view` returns a `DomNode<NumericControl.Action>` resulting in a type mismatch. `UI.map` resolves this problem by lifting the action type of the sub app to the action type of the composing app by simply mapping it to the respective composing action.
    
![VectorControl](http://image.ibb.co/c3MFR5/vectorcontrol.png)

The deep nesting of DOM nodes results from the quite cumbersome way to specify tables in HTML. Further, the vector control is probably not the most elegant control you have ever seen. However, we will stick to the this level of verbosity for explanatory reasons. Using the UI primitives of Aardvark.Media results in something more like this:

```fsharp
Html.SemUi.accordion "Scale" "Expand" true [
    div [] [Vector3d.view model.scale |> UI.map V3dMessage]
]
```

![nice vector control](https://i.imgur.com/kb9yfB2.png)

In the described implementation we used composition to build a vector control by just reusing our numeric control code. In the same way we can compose a transformation app for manipulating 3 vectors for translation, rotation, and scale. Instead of implementing this step by step we use it to revisit the composition illustration from earlier filling it with actual code.

![Elm architecture using composition](https://i.ibb.co/kcnnVp2/0-elmcomposition.png)



In this chapter we covered how the meaning of model-update-view and what apps look like in Aardvark.Media. We built a small app from scratch and composed a more powerful app from that. We further illustrated how to use domnodes which ultimately emit html and javascript code for our GUI.

Before expanding our example with a 3D view we will revisit the ELM architecture and cover incremental evaluation.

## Incremental Evaluation

When naively implementing the ELM architecture illustrated above we execute the whole view function on every update of the model. This does not scale well with larger DOM trees, larger SceneGraphs, nor high frequency updates, such as camera movement. We actually want to only update those parts of the scene which have actually changed - so we want **incremental updates**.

<img src="https://i.ibb.co/3NLB6Fr/1-Incremental.png" alt="drawing" width="800"/>

Aardvark.Rendering is a powerful rendering engine which supports incremental updates of 3D scenes, while Aardvark.Media does the same thing for DomNodes. We will not go into details here (refer to publications) but at the heart of all this is the **Adaptive System**. Instead of specifying on how to react to change explicitly a dependency is created between a data field in the model and a visual representation, e.g. a color : C4b and the rendering color of an Sg.Cube.

Within our nice unidirectional dataflow we don't want to use the mod system directly. Therefore, a compile step generates an `AdaptiveModel` from our `Model`, translating every data field to an `AVal` field which is aware of being changed. Most `Sg` nodes take `AVal` versions and for GUI elements there are incremental tags, such as `Incremental.Text` taking an `AVal<string>`.

![incremental elm loop with code](https://i.ibb.co/DKqbPbz/2-Incremental-Example.png)

Here the incremental loop is illustrated with actual code. Our model contains a 3D vector (`V3d`) specifying a scale. Our compiler, **the diff generator**, generates an `AdaptiveModel` wrapping the V3d into a mod. Our 3D view shows a cube which is transformed and further triggers a reset action on double click. `Sg.trafo` takes `AVal<Trafo3d>`. To generate an `AVal<Trafo3d>` we use Mod.map and specify a mapping `AVal<V3d> -> AVal<Trafo3d>`. The `Sg` view and the `DomNode` view can both trigger a reset action which changes our model. This change is reflected in an update of AdaptiveModel.scale which only triggers a reevaluation of `Sg.trafo`.

