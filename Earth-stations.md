Station data are available from mancufacturers, if not ask them. You should get a databook and a measurement protocol for a professional station. Aperture and pointing accuracies are important parameters of a station. A big dish is of no use if it's not properly fixed or moved with inaccurate motors. Do not trust all consumer stuff data, like LNBs from the supermarket with a noise figure of 0.2dB, that's often not true.
Earth station related data
A 	m2 	Antenna physical aperture area
c 	m/s 	speed of light = 2.997925 × 108
d 	m 	Parabolic antenna diameter
f 	Hz 	frequency
F[dB] 	dB 	Noise figure
gx 	dBi 	Antenna gain (relative to gain of an isotropic radiator that is linearly polarized)
λ 	m 	wavelength = c / f
ηx 	1 	Efficiency, a value between 0 and 1, or in %
Pr 	W 	Reflected power due to mismatched load
Pd 	W 	Delivered power that reaches the load
Pf 	W 	Forward power from the generator, also named incident power
Tsys 	K 	System noise temperature, see propagation theory site
Tsys,nom 	K 	Nominal system noise temperature used by component manufacturers
Parabolic dish types of construction

Antenna gain depends on dish size, dish profile accuracy, feed illumination and blockage from feed assembly. Whether the dish is circular or elliptical does not matter too much, assuming the feed is designed to match the dish shape by appropriately distributing the power across the dish surface. Typically the power density in the middle of the dish will be about 14dB higher than at the edges. 11dB edge taper gives a better gain, 16dB reduces the sidelobes.

In the uplink direction, the power spectral density you transmit into adjacent satellites must be limited by reducing sidelobe emissions. This may be achieved by reducing the power or under-illuminating the dish. Sidelobes are improved if there is little scattering from obstructions like the feed assembly or the dish edges. Also, having extended corners across a particular direction will help, so an elliptical or diamond shaped dish will have better sidelobe discrimination along its widest axis. If this axis is orientated along the orbit, interference to and from the adjacent satellites will be minimised (typically -28dB).

Poor cross-polarisation isolation causes interference to and from other services. It's very much a function of feed design and position. An offset feed has a bad cross-pol isolation and that is tried to compensate with a rather long and mechanically awkward focal length (f/d=0.8), or using a gregorian sub-reflector, or a special, expensive, mode-matched feed. Also adjusting the polarisation angle very carefully is essential. A cross-pol interference of -29dB is typical, perhaps -20dB in the worst case for the cheapest of receive only dishes.
Antenna half power beamwidth HPBW (3-dB beamwidth)

In a plane containing the direction of the maximum of a beam, the angle between the two directions in which the radiation intensity is one half the maximum value of the beam. HPBW depends on how the feed horn illuminates the dish. The cosine aperture illumination distribution is close to the average if the illumination method adopted is not known.
φ3dB[deg] = x / (f[GHz] × d[m])
aperture illumination distribution: 	x:
uniform 	17.508
cosine 	21.825
cosine2 	25.243
pedestal 	19.936

Image antennapattern.png
Pointing attenuation

In practice the pointing accuracy is normally kept within one third of the half power beamwidth. The bigger the parabolic dish, the smaller is it's beamwidth and the better it has to be pointed. But big dishes are more difficult to adjust and have a higher wind load. Dishes with diameters of about 5m and more are supplied with automatic tracking motors to correct pointing errors with the help of a tracking beacon.

φ1 pointing accuracy dish to the satellite (≈ 10-30% of the half power beamwidth).
φ2 pointing stability due to wind and ageing. (≈ 0.2-0.5 degrees)
φ3 station keeping accuracy of the satellite (≈ ±0.16 degrees)

Pointing attenuation in dB: apoint ≈ 12 × (φ12 + φ22 + φ32) / (φ3dB)2
Efficiency of an aperture-type antenna

Aperture A: A surface near or on an antenna, on which it is convenient to make assumptions regarding the field values for the purpose of computing fields at external points. The aperture is often taken as that portion of a plane surface near the antenna, perpendicular to the direction of maximum radiation, through which the major part of the radiation passes.

Following efficiencies are defined very different in literature, but these definitions are the most logical ones:

Antenna efficiency ηa: is concerned with the effectiveness of an antenna in directing or collecting radiated power. It's the antenna system overall efficiency. It might be reduced to optimize other characteristics like low sidelobe level.
The effective area of a receiving antenna is the ratio of the delivered power at the antenna terminal to the power density over the whole aperture area. The antenna efficiency for a specified planar aperture is the effective area to the physical aperture area.

η a = effective area A e physical aperture area A with A e = terminal power [ W ] overall power density [ W / m 2 ] %eta_{a} = {"effective area" `A_{e}} over {"physical aperture area" `A} ~"with" `A_{e} = {"terminal power" `[W]} over {"overall power density" `[W/m^{2}]}

Aperture efficiency (illumination factor) ηap = ηil × ηsp × ηbl × ηre
Includes all efficiencies that affect aperture and radiation pattern, co and cross-pol components are included: