Each node can have a representation that represents a UI element and can be dragged into the workspace, for example. 

The Node Representation contains a Concrete Node, which is instantiated when the creation is triggered. The Custom Representation is therefore only a blueprint that is displayed in the toolbox.

To use it as representation, the interface INodeRepresentation must be implemented, which only needs the property NodeTemplate (of type INode).

This describes which node is depicted by the representation.


```csharp
/// <summary>
    /// Interaction Logic for ConstantNodeTemplate.xaml
    /// </summary>
    public partial class ConstantNodeTemplate : UserControl,INodeRepresentation
    {
        private Nullable<Point> dragStart = null;
        private Point startPoint;

        public ConstantNodeTemplate()
        {
            InitializeComponent();
            //this.Title.Content = "Simple Node";
            this.MouseDown += OnMouseDown;
            this.MouseMove += OnMouseMove;
            this.MouseUp += OnMouseUp;
            this.PreviewMouseLeftButtonDown += OnPreviewMouseLeftButtonDown;
        }

        private void OnPreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            this.startPoint = (e.GetPosition(null));
        }

        private void OnMouseDown(object sender, MouseButtonEventArgs e)
        {
            var element = (sender as UIElement);
            dragStart = e.GetPosition(element);
            element.CaptureMouse();
        }

        private void OnMouseUp(object sender, MouseButtonEventArgs e)
        {
            var element = (sender as UIElement);
            dragStart = null;
            element.ReleaseMouseCapture();
        }

        private void OnMouseMove(object sender, MouseEventArgs e)
        {
            Point mousePos = e.GetPosition(null);
            Vector diff = startPoint - mousePos;

            if (e.LeftButton == MouseButtonState.Pressed &&
                (Math.Abs(diff.X) > SystemParameters.MinimumHorizontalDragDistance ||
                 Math.Abs(diff.Y) > SystemParameters.MinimumVerticalDragDistance))
            {
                // Initialize the drag & drop operation
                DataObject dragData = new DataObject("node-template", this); // TODO: Doublecheck here!
                System.Windows.DragDrop.DoDragDrop(this, dragData, DragDropEffects.Move);
            }
        }

        public INode NodeTemplate
        {
            get
            {
                return new ConstantNode();
            }
            set
            {
                return;
            }
        }
    }
```

The example uses the following markup to visualize the NodeRepresentation

```xml
<UserControl x:Class="NodeCalculator.CustomNodes.CustomRepresentation.ConstantNodeTemplate"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:NodeCalculator.CustomNodes.CustomRepresentation"
             mc:Ignorable="d" Width="80" Height="50"
             d:DesignHeight="450" d:DesignWidth="800">
    <Grid>
        <Border BorderBrush="#FF0BFF85" BorderThickness="1" HorizontalAlignment="Left" Height="50" VerticalAlignment="Top" Width="80" CornerRadius="3" Background="#FF252525">
            <Label Name="Title" Content="Constant" HorizontalContentAlignment="Center" VerticalContentAlignment="Center" Foreground="#FF0BFF85"/>
        </Border>

    </Grid>
</UserControl>
```

To view the full example, please take a look into the Example Folder of AstraNodes. There you can find more info about the representation.