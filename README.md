# Ex05 Image Carousel
## Name: YADHAV G P
## REG NO: 212223230247
## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
## App.jsx:
```
import { useState, useEffect } from "react";
import "./App.css";

import sun from "./sun.webp";
import moon from "./moon.webp";
import earth from "./earth.webp";

function App() {

  const images = [
    { src: sun, alt: "Sun" },
    { src: moon, alt: "Moon" },
    { src: earth, alt: "Earth" }
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex(
      (prev) => (prev + 1) % images.length
    );
  };

  const prevImage = () => {
    setCurrentIndex(
      (prev) => (prev - 1 + images.length) % images.length
    );
  };

  useEffect(() => {

    const interval = setInterval(() => {
      nextImage();
    }, 3000);

    return () => clearInterval(interval);

  }, []);

  return (

    <div className="carousel">

      <h1>🌞 Cosmic Carousel 🌙</h1>

      <div className="image-container">

        <button
          className="nav-btn"
          onClick={prevImage}
        >
          ❮
        </button>

        <img
          key={currentIndex}
          src={images[currentIndex].src}
          alt={images[currentIndex].alt}
          className="fade"
        />

        <button
          className="nav-btn"
          onClick={nextImage}
        >
          ❯
        </button>

      </div>

      <div className="dots">

        {images.map((_, index) => (

          <span
            key={index}
            className={
              index === currentIndex
              ? "dot active"
              : "dot"
            }

            onClick={() =>
              setCurrentIndex(index)
            }

          ></span>

        ))}

      </div>

    </div>

  );

}

export default App;
```

## App.css:
```
import { useState, useEffect } from "react";
import "./App.css";

import sun from "./sun.webp";
import moon from "./moon.webp";
import earth from "./earth.webp";

function App() {

  const images = [
    { src: sun, alt: "Sun" },
    { src: moon, alt: "Moon" },
    { src: earth, alt: "Earth" }
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  const nextImage = () => {
    setCurrentIndex(
      (prev) => (prev + 1) % images.length
    );
  };

  const prevImage = () => {
    setCurrentIndex(
      (prev) => (prev - 1 + images.length) % images.length
    );
  };

  useEffect(() => {

    const interval = setInterval(() => {
      nextImage();
    }, 3000);

    return () => clearInterval(interval);

  }, []);

  return (

    <div className="carousel">

      <h1>🌞 Cosmic Carousel 🌙</h1>

      <div className="image-container">

        <button
          className="nav-btn"
          onClick={prevImage}
        >
          ❮
        </button>

        <img
          key={currentIndex}
          src={images[currentIndex].src}
          alt={images[currentIndex].alt}
          className="fade"
        />

        <button
          className="nav-btn"
          onClick={nextImage}
        >
          ❯
        </button>

      </div>

      <div className="dots">

        {images.map((_, index) => (

          <span
            key={index}
            className={
              index === currentIndex
              ? "dot active"
              : "dot"
            }

            onClick={() =>
              setCurrentIndex(index)
            }

          ></span>

        ))}

      </div>

    </div>

  );

}

export default App;
```

## main.jsx:
```
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)

```

## OUTPUT
<img width="1875" height="965" alt="image" src="https://github.com/user-attachments/assets/da5859f7-0ad3-4fb9-aa22-fb74b19118e7" />
<img width="1873" height="963" alt="image" src="https://github.com/user-attachments/assets/b58212d8-8354-48ef-97bb-8da03af1738e" />
<img width="1877" height="966" alt="image" src="https://github.com/user-attachments/assets/797a342b-3ce8-4202-9582-a7b91e8ba573" />


## RESULT
The program for creating Image Carousel using React is executed successfully.
