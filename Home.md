/*package whatever //do not write package name here */

import java.io.*;
import java.awt.Color;
import java.util.function.Function;
import java.util.stream.Stream;

class Camera {
    
    private Function<Color , Color> filter;
    
    public Camera () { setFilters() ;}
    public Color  capture(final Color inputColor){
        final Color processedColor = filter.apply(inputColor);
        
        return processedColor;
    } 
    
    
    public void setFilters( final Function <Color , Color>... inputFilters){
        filter = 
        Stream.of(inputFilters)
                   .reduce((filter, next) -> filter.compose(next))
                    .orElse(color -> color);
        
        
       // filter.compose(inputFilters);
    }
    
    public static void main(final String[] args) {
        System.out.println("GFG"); 
        
       //private Function<Color , Color> filter1 = 
        
        Camera cam = new Camera ();
       // cam.capture(new Color (200,100,200));
       System.out.println(cam.capture(new Color (200,100,200)));
        
    }
    
}
