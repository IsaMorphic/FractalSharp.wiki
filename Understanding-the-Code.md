## Understanding the Code

This document was created to preserve the meaning behind this code, as well as maintain its usefulness to others.  It contains a full map of all classes, structures, and namespaces used in this project.  To see more details about a specific class and its members, click the corresponding link.  

--------------------------------------------

+ Mandelbrot (namespace)
    + Mandelbrot.Rendering (namespace)
        + Mandelbrot.Imaging (namespace)
            + DirectBitmap (class)
            + RGB (struct)
        + MandelbrotRenderer (class)
        + RenderSettings (class)
    + Mandelbrot.Utilities (namespace)
        + IGenericMath\<T\> (interface)
        + DoubleMath (class) | Inherits IGenericMath\<Double\>
        + QuadrupleMath (class) | Inherits IGenericMath\<Quadruple\>
    + Mandelbrot.Movies (namespace)
        + MandelbrotMovieRenderer | Inherits MandelbrotRenderer
        + ZoomMovieSettings | Inherits RenderSettings

