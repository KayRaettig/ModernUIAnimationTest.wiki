#Code example  
###How to use ModernUIAnimation

1. Add a namespace reference to your xaml file  
```xaml
xmlns:at="clr-namespace:ModernAnimationTest"
```

2. Add a reference to the interactivity namespace to your xaml  
```xaml
xmlns:l="http://schemas.microsoft.com/expression/2010/interactivity"
```

3. Select your control and create an instance of the behavior  
```xaml
        <StackPanel>
            <l:Interaction.Behaviors>
                <at:AnimationBehavior InAnimation="Left"/>
            </l:Interaction.Behaviors>
            <TextBlock Text="some ui caption"
                       Margin="15"
                       FontSize="40"
                       FontFamily="Segoe UI Light"/>
            <Button Height="25" Content="And a non functional button"/>
        </StackPanel>
```

And you're done!
Have a look at the [[available parameters|https://github.com/KayRaettig/ModernUIAnimation/wiki/Parameters]] for more information