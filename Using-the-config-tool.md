The I.M.T.A runtime uses a serialized collection of UserObjects to instruct it how to behave. To create this collection use the included configuration tool to set up your own objects.

*IMPORTANT*
Make sure to click the save buttons on your objects **A lot** some instructions only save when its button is clicked
*IMPORTANT*

Most of the tool should be usable right off the bat, but some need a bit more explaining.

## XAML Animation file
The animation file linked to the object must be written in XAML as an XML file. The config tool uses the text for this file to create your animations in the game.
When writing the animation use a story board to animate the object.
Here is an example of an animation

`
  <Ellipse xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:IMTA"
        mc:Ignorable="d"
           >
                <Ellipse.Fill>Yellow</Ellipse.Fill>
                <Ellipse.Height>100</Ellipse.Height>
                <Ellipse.Width>100</Ellipse.Width>
                <Canvas.Top>50</Canvas.Top>
                <Ellipse.Triggers>
                    <EventTrigger RoutedEvent="Label.Loaded">
                        <EventTrigger.Actions>
                            <BeginStoryboard>
                                <Storyboard x:Name="Animation" TargetProperty="Width">
                                    <DoubleAnimation From="100" To="150" Duration="0:0:5"/>
                                </Storyboard>
                            </BeginStoryboard>
                        </EventTrigger.Actions>
                    </EventTrigger>
                </Ellipse.Triggers>
            </Ellipse>`

Make sure to include the XML namespaces or the runtime wont be able to read your text.

## Restrictions on image files
gif files are not supported so far.

## Loading an object file
The runtime uses its config file to locate the the data file.