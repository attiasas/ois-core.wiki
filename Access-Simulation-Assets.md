In an OIS simulation project, all assets (such as images, sounds, and other resources) must be stored inside the `simulation/assets/` directory. These assets will be packaged along with the simulation when exporting for different platforms. Accessing these assets in a platform-independent manner is made simple through the `Assets` class.

For example:
```css
simulation/
└── assets/
    ├── images/
    │   └── test-image.png
    ├── sounds/
    └── fonts/
```
The assets will be included with your simulation when exported.

### Accessing Assets in Code

To access an asset in your code, use the Assets class. This class provides a method to retrieve the path to an asset relative to the simulation/assets directory, ensuring platform-agnostic access.
```java
String imagePath = Assets.get("images/test-image.png");
```

for example:
```java
import com.badlogic.gdx.graphics.Texture;
import org.ois.core.project.Assets;
import org.ois.core.state.IState;

public class MyState implements IState {
    Texture img;
    
    @Override
    public void enter(Object... parameters) {
        // Load the image from the assets directory
        img = new Texture(Assets.get("images/test-image.png"));
    }
}
```

---
#### Go Back to [Developer's Guide](https://github.com/attiasas/ois-core/wiki#developers-guide)