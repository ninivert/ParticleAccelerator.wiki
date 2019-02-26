# Folder structure

- `/`: `Makefile`, `README.md`
- `/bin`: executables
- `/build`: compiled files (`.o`)
- `/test`: test scripts (`.cpp`, `.sh`)
- `/lib`: third party libraries (openGL, Qt, etc.)
- `/data`: images, saves, config, etc.
- `/src`: source code
- `/src/lib`: class implementations (`.cpp`)
- `/src/includes`: class headers (`.h`)

# Class structure

```cpp
class Foo {
public:
	// Constructor, destructor
	Foo(double, double, double);
	~Foo();

	// Getters
	double getX();

	// Setters
	void setX(double);

	// Methodes de surcharge
	string __stringify__() const;

	// Methodes
	void draw();


private:
	// Private methods and values 
}
```