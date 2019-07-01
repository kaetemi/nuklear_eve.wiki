# The guideline to port the Nuklear EVE framework to other MCU
<style>
#h1{
    font-weight: bold;
}
.text-middle{
      text-align: center;
}
</style>

<ol>
  <li id="h1">Prepare porting environment</li>
    <div>>The porting environment of the new MCU need to build below files:</div>
        <ol>
            <li>All files in nuklear_eve/src</li>
            <li>All files in nuklear_eve/dependencies</li>
            <li>All files in nuklear_eve/demo</li>
            <li>overview.c, node_editor.c and calculator.c in nuklear/demo/</li>
        </ol>
    
    <p>All the header files are stored at same folder, except the nuklear.h is stored in nuklear/</p>
    
  <li id="h1">Define build flag for new MCU</li>
    <p>1. Open header file nuklear_eve\dependencies\eve_hal\EVE_Config.h and add a new comment for new MCU's macro name, such as "STM32L476GDISCOVERY" Inside "Platform target" group.</p>
    
    <p>2. Add the new MCU's macro name created in step 1 and the EVE platform such as "EVE_GRAPHICS_BT815" to the build flag.</p>
    
  <li id="h1">Implement interface for new MCU</li>
    <p>Each MCU host platform have to implement a list of interface functions designed by Nuklear EVE framework. These implementation should be done in a separated source file</p>
        
    <p>The newly source file and header file should be named "EVE_HalImpl_[MCU_NAME].c" and "EVE_HalImpl_[MCU_NAME].h", and should be placed inside nuklear_eve\dependencies\eve_hal</p>
    
    <p>Below are list of interface functions should be implemented </p>
            <ol>
                <li>void EVE_HalImpl_initialize();                                                                                                    </li>
                <li>void EVE_HalImpl_release();                                                                                                       </li>
                <li>uint32_t EVE_millis();                                                                                                            </li>
                <li>void EVE_sleep(uint32_t ms);                                                                                                      </li>
                <li>void EVE_Mcu_initialize();                                                                                                        </li>
                <li>void EVE_Millis_initialize();                                                                                                     </li>
                <li>void EVE_HalImpl_defaults(EVE_HalParameters *parameters);                                                                         </li>
                <li>bool EVE_HalImpl_open(EVE_HalContext *phost, EVE_HalParameters *parameters);                                                      </li>
                <li>void EVE_HalImpl_close(EVE_HalContext *phost);                                                                                    </li>
                <li>void EVE_HalImpl_idle(EVE_HalContext *phost);                                                                                     </li>
                <li>void EVE_Hal_startTransfer(EVE_HalContext *phost, EVE_TRANSFER_T rw, uint32_t addr);                                              </li>
                <li>void EVE_Hal_endTransfer(EVE_HalContext *phost);                                                                                  </li>
                <li>void EVE_Hal_flush(EVE_HalContext *phost);                                                                                        </li>
                <li>uint8_t EVE_Hal_transfer8(EVE_HalContext *phost, uint8_t value);                                                                  </li>
                <li>uint16_t EVE_Hal_transfer16(EVE_HalContext *phost, uint16_t value);                                                               </li>
                <li>uint32_t EVE_Hal_transfer32(EVE_HalContext *phost, uint32_t value);                                                               </li>
                <li>void EVE_Hal_transferMem(EVE_HalContext *phost, uint8_t *result, const uint8_t *buffer, uint32_t size);                           </li>
                <li>void EVE_Hal_transferProgmem(EVE_HalContext *phost, uint8_t *result, eve_progmem_const uint8_t *buffer, uint32_t size);           </li>
                <li>uint32_t EVE_Hal_transferString(EVE_HalContext *phost, const char *str, uint32_t index, uint32_t size, uint32_t padMask);         </li>
                <li>void EVE_Hal_hostCommand(EVE_HalContext *phost, uint8_t cmd);                                                                     </li>
                <li>void EVE_Hal_hostCommandExt3(EVE_HalContext *phost, uint32_t cmd);                                                                </li>
                <li>void EVE_Hal_powerCycle(EVE_HalContext *phost, bool up);                                                                          </li>
                <li>void EVE_Hal_setSPI(EVE_HalContext *phost, EVE_SPI_CHANNELS_T numchnls, uint8_t numdummy);                                        </li>
                <li>bool EVE_UtilImpl_bootupDisplayGpio(EVE_HalContext *phost);                                                                       </li>
        </ol>
        <br>
    <li id="h1">Build and run</li>
    <p>Build source code with MCU's toolchain, connect hardware and run, the Nuklear EVE start screen shall be seen on LCD</p>
</ol>
<br>
<p class="text-middle">End</p>


