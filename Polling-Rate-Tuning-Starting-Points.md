## PMW3610 125Hz (8 ms interval)

`scale` and `scale-div` are based on the `zip_scroll_scaler 4 675` configuration.  
If this value changes, adjusting `stop` as well can improve the feel of how scrolling comes to rest.

```
start      = <45>;                             /* default 40 */                                                             
move       = <90>;                             /* default 80 */
scale      = <4>;                              /* default 1000 */                                                           
scale-div  = <675>;                            /* default 1000 */ 
```


## PMW3610 250Hz (4 ms interval)

`scale` and `scale-div` are based on the `zip_scroll_scaler 4 675` configuration.  
If this value changes, adjusting `stop` as well can improve the feel of how scrolling comes to rest.

```
start      = <45>;                             /* default 40 */
move       = <100>;                            /* default 80 */
stop       = <4>;                              /* default 7 */
friction   = <18>;                             /* default 35 */
scale      = <4>;                              /* default 1000 */
scale-div  = <675>;                            /* default 1000 */
```
