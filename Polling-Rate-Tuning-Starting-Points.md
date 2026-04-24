## PMW3610 125Hz (25mm ball)

`scale` and `scale-div` are based on the `zip_scroll_scaler 4 675` configuration.  
If this value changes, adjusting `stop` as well can improve the feel of how scrolling comes to rest.

```
start      = <45>;                             /* default 40 */                                                             
move       = <85>;                             /* default 80 */
scale      = <4>;                              /* default 1000 */                                                           
scale-div  = <675>;                            /* default 1000 */ 
```



## PMW3610 250Hz (25mm ball)

`scale` and `scale-div` are based on the `zip_scroll_scaler 4 675` configuration.  
If this value changes, adjusting `stop` as well can improve the feel of how scrolling comes to rest.

```
start      = <45>;                             /* default 40 */
move       = <85>;                             /* default 80 */
stop       = <6>;                              /* default 7 */
tick       = <4>;                              /* default 8 */
min-events = <20>;                             /* default 10 */
decel-samples = <6>;                           /* default 3 */
suppress-limit = <100>;                        /* default 50 */
decay-fast = <995>;                            /* default 990 */
decay-slow = <995>;                            /* default 990 */
decay-tail = <995>;                            /* default 990 */
peak-decay = <995>;                            /* default 990 */
friction   = <10>;                             /* default 35 */
scale      = <4>;                              /* default 1000 */
scale-div  = <675>;                            /* default 1000 */
```
