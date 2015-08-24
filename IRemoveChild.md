##An interface you should know about

#IRemoveChild

```csharp
public interface IRemoveChild
    {
        void RemoveChild(object child);
    }
```
This interface is intended to provide the internal algorithm that deals with the visual tree with a way to handle the contents of custom controls (which don't follow the regular patterns of inheriting from Panel or ItemsControl and the like).

If implemented by a custom control which then shall be animated, the algorithm is able to communicate with the control in question and perform necessary operations.