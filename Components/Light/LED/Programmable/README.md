<img src="/assets/images/light.png" width="80%" height="80%" />
 
# Programmable LED

> Set colors for individual pixels on a strip or display

When you want different lights on a strip to show different colors, look for addressable LEDs. You tell each **pixel** what color to show, and its driver keeps it lit for you.

A pixel is one light or a group of lights that always change together. If three LEDs share one pixel, count them as one when setting up your software.

<img src="images/led-pixel-grouping.svg" width="100%" height="100%" />

## Choose The Interface

| Need | Look For |
| --- | --- |
| Simple data wiring | A timed single-data-line part such as [WS2812B](https://done.land/components/light/led/programmable/ws2812/) |
| A dedicated white emitter | An RGBW variant such as [SK6812 RGBW](https://done.land/components/light/led/programmable/sk6812/), with a matching software setting |
| A separate clock and higher update rates | A clocked device such as [APA102](https://done.land/components/light/led/programmable/apa102/) |
| A backup data path | [WS2813](https://done.land/components/light/led/programmable/ws2813/) or a device with a documented equivalent behavior |
| Separate LEDs or grouped pixels | [WS2811](https://done.land/components/light/led/programmable/ws2811/) external driver, or an [APA106](https://done.land/components/light/led/programmable/apa106/) through-hole pixel for a single indicator |

## Wiring And Power

Check what voltage goes to the strip and what the first LED expects on its data pin. A 3.3 V data signal can seem to work on a 5 V strip and still be too low for reliable use.

Check the guaranteed levels on both devices and use a suitable level shifter if needed. In the software, choose the right color order, number of bits per pixel and pause between updates for your LEDs.

Start at the end where the arrows point into the strip. That’s where the microcontroller’s data wire goes, on the pad marked **DIN**.

Connect the grounds together. Add a clock wire if the strip has a separate clock input.

Check the diagram for your board or LED before wiring it. Four legs alone don’t tell you which ones take power and which ones carry data.

<img src="images/led-addressable-data-chain.svg" width="100%" height="100%" />

<details><summary>How can the controller keep the pulses on time?</summary><br/>

Some libraries use a hardware feature such as the ESP32’s RMT peripheral to send pulses at precise times. Check that your library supports the chip and peripheral you have.

</details>

Choose the power supply and wiring for the brightest pattern you plan to use. Find out how much current that pattern draws from the strip’s documentation or by measuring a sample. Use that figure to choose the wires, connectors and protection as well.

If the far end changes color or starts resetting, measure the voltage at the first and last pixel while the strip is lit. A drop along the strip is a common reason for those symptoms.

<img src="images/led-strip-voltage-check.svg" width="100%" height="100%" />

If you add power feeds along the strip, size and protect each feed. Only connect the positive outputs of independent power supplies together if they’re designed for it.

## Strips, Matrices And Individual Pixels

* **Strips** — cut them only at the marks. If the LEDs are packed closer together, the strip can use more current and get hotter per metre.

  Try the actual strip with your diffuser to see how closely the LEDs need to be spaced.
* **Matrices:** Verify the data start corner and row order. On many matrices the data snakes across one row and back across the next.

<img src="images/led_matrix_overview_t-d16d5a9465-427w.webp" width="50%" height="50%" />

* **Individual pixels:** Use a small breakout, a cut segment that retains its needed components, or an addressable through-hole LED with a verified pinout.

<img src="images/led_ws8212_single_back_t-de3a2e13e4-427w.webp" width="50%" height="50%" />

<img src="images/led_ws8212_single_front_t-0a9d8c3348-427w.webp" width="50%" height="50%" />

## Frame Rate Considerations

If you want smooth animation, check how quickly you can send a new set of colors to the whole strip. The more pixels on one wire, the longer each update takes.

Add the pause required by your LEDs after all the colors have been sent. If updates get missed, check the pause and pulse timing against the datasheet for the part you have.

<details><summary>What tells an LED when a new frame starts?</summary><br/>

A one-wire pixel reads the bits from the length of the high pulses. A longer low interval marks the end of the data and tells the LEDs to use their new colors.

</details>

<details><summary>How do I estimate the update rate?</summary><br/>

For 24-bit RGB at 800,000 bit/s, sending the color for one pixel takes 30 µs.

`Frame time (s) = pixels × bits_per_pixel / bit_rate + reset_time_s`

| Example | Wire Time At 800 kbit/s, Including An Illustrative 300 µs Reset | Wire-Limited Rate |
| --- | ---: | ---: |
| 1 m at 144 RGB pixels/m | 4.62 ms | About 216 frames/s |
| 20 m at 90 RGB pixels/m | 54.30 ms | About 18.4 frames/s |

Use 32 bits in the calculation for the usual RGBW format. Check the datasheet for other formats.

</details>

Your controller may update the strip more slowly than the calculation suggests. It also has to prepare the colors, handle any network data, and run the code that sends the frame.

If you’ll film the strip or use it for persistence-of-vision effects, check its **internal PWM frequency** too. That’s how fast the LEDs blink to change brightness, separate from how often you send new colors.

<details><summary>PowerShell frame-rate calculator</summary><br/>

Run this script in a **PowerShell** shell to define the new command `Get-LedStripDetail`:

```powershell
function Get-LedStripDetail
{
  [CmdletBinding(DefaultParameterSetName='framerate')]
  param
  (
    [Parameter(ParameterSetName='framerate', Mandatory)]
    [ValidateRange(1,1000000)]
    [int]
    $Framerate,
    
    [Parameter(ParameterSetName='framerate', ValueFromPipeline)]
    [Parameter(ParameterSetName='ledpermeter', Mandatory, ValueFromPipeline)]
    [int]
    $LedPerMeter,
    
    [ValidateRange(0,1000000)]
    [int]
    $ResetTimeMicroSec=300,
    
    [switch]
    $IncludeWhiteLed,
    
    [ValidateRange(1,10000)]
    [int]
    $DataRateKhz=800,
    
    [Parameter(ParameterSetName='ledpermeter', Mandatory)]
    [double]
    $StripLengthCm,
    
    [Parameter(ParameterSetName='totalled', Mandatory)]
    [ValidateRange(1,1000000)]
    [int]
    $TotalLedCount
  )
  
  process
  {
    if ($PSCmdlet.ParameterSetName -eq 'ledpermeter')
    {
      $TotalLedCount = [int][Math]::Floor($LedPerMeter * $StripLengthCm / 100)
    }
    
    if ($PSCmdlet.ParameterSetName -ne 'framerate' -and $TotalLedCount -lt 1)
    {
      throw 'The specified strip length and density must yield at least one pixel.'
    }

    $bits = if ($IncludeWhiteLed)
    { 
      32 
      $type = 'RGBW'
    }
    else
    { 
      24
      $type = 'RGB'
    }
    
    $timeforSinglePackage = $bits / ($DataRateKhz * 1000)
    
    if ($PSCmdlet.ParameterSetName -eq 'framerate')
    {
      $resetTime = $ResetTimeMicroSec / 1000000
      $datarate = $DataRateKhz * 1000
      
      [int]$totalLed = [Math]::Max(0, [Math]::Floor($datarate * (1/$framerate-$resetTime)/$bits))
      
      
      if ($PSBoundParameters.ContainsKey('ledpermeter'))
      {
        [PSCustomObject]@{
          LedCount = $totalLed
          Type = $type
          StripType = "${LedPerMeter}LED/m"
          StripLengthCm = [Math]::Round(($totalLed / $LedPerMeter) * 100, 1)
        }
      }
      else
      {
        [PSCustomObject]@{
          LedCount = $totalLed
          Type = $type
          StripType = 'n/a'
          StripLengthCm = 'n/a'
        }       
      }
    }
    else
    {
      # led count is given
      $timeForPackage = $timeforSinglePackage * $TotalLedCount
      $totalPackageTime = $timeForPackage + ($ResetTimeMicroSec/1000000)
    
      $wire_frames_per_s = 1 / $totalPackageTime
    
      [PSCustomObject]@{
        LedCount = $TotalLedCount
        Type = $type
        Framerate = [Math]::Round($wire_frames_per_s, 1)
        'FrameTime (µs)' = [Math]::Round($totalPackageTime * 1000000, 1)
      }
    }
  }
}
```



For a known number of RGB pixels, use the data rate and reset interval from your part's datasheet. The calculator reports the wire-time limit in frames per second and total frame time in microseconds.

```powershell
Get-LedStripDetail -TotalLedCount 144 -DataRateKhz 800 -ResetTimeMicroSec 300
60,144 | Get-LedStripDetail -StripLengthCm 100 -DataRateKhz 800 -ResetTimeMicroSec 300
Get-LedStripDetail -Framerate 60 -LedPerMeter 60 -IncludeWhiteLed -ResetTimeMicroSec 300
```

In the first example, the result is 216.5 frames/s and 4,620 µs. The last example gives up to 409 RGBW pixels at 60 frames/s on one chain under those timing assumptions.

</details>

* [Worldsemi: WS2812B-V5/W timing and electrical specifications](https://www.world-semi.com/web/userfiles/productfile/WS2812B_V5WDatasheet_V6.1_EN.pdf)
* [WLED: Compatible LED strips and controller choices](https://kno.wled.ge/basics/compatible-led-strips/)

> Tags: Addressable LED, Pixel Protocol, RGBW, Data Level Shifting, LED Power Injection, LED Frame Rate, Pixel Density

[Visit Page on Website](https://done.land/components/light/led/programmable?668154031318243445) - created 2024-03-10 - last edited 2026-12-19
