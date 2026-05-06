# AGSL-LiquidGlass
## 基于 Android 13+ 所实现的高性能全新液态玻璃Liquid Glass，正在全面开发中
源码公式：
```java
@Language("AGSL")
    private static final String LIQUID_GLASS_SHADER_SRC =
            "uniform shader backdrop;\n" +
            "uniform float2 size;\n" +
            "uniform float cornerRadius;\n" +
            "uniform float blurRadius;\n" +
            "uniform float refractionStrength;\n" +
            "uniform float edgeReflectionStrength;\n" +
            "uniform float reflectionSpreadStrength;\n" +
            "uniform float innerReflectionStrength;\n" +
            "uniform float chromaticDispersionStrength;\n" +
            "uniform float verticalReflectionSuppression;\n" +
            "float roundedRectSdf(float2 p, float2 halfSize, float radius) {\n" +
            "    float2 core = max(halfSize - radius, 0.0);\n" +
            "    float2 q = abs(p) - core;\n" +
            "    return length(max(q, 0.0)) + min(max(q.x, q.y), 0.0) - radius;\n" +
            "}\n" +
            "float2 roundedRectNormal(float2 p, float2 halfSize, float radius) {\n" +
            "    float eps = 1.0;\n" +
            "    float2 ex = float2(eps, 0.0);\n" +
            "    float2 ey = float2(0.0, eps);\n" +
            "    float dx = roundedRectSdf(p + ex, halfSize, radius) - roundedRectSdf(p - ex, halfSize, radius);\n" +
            "    float dy = roundedRectSdf(p + ey, halfSize, radius) - roundedRectSdf(p - ey, halfSize, radius);\n" +
            "    float2 g = float2(dx, dy);\n" +
            "    float len2 = dot(g, g);\n" +
            "    if (len2 < 0.00001) return float2(0.0, -1.0);\n" +
            "    return normalize(g);\n" +
            "}\n" +
            "float smooth01(float x) {\n" +
            "    x = clamp(x, 0.0, 1.0);\n" +
            "    return x * x * (3.0 - 2.0 * x);\n" +
            "}\n" +
            "float luminance(half4 color) {\n" +
            "    return dot(float3(float(color.r), float(color.g), float(color.b)), float3(0.2126, 0.7152, 0.0722));\n" +
            "}\n" +
            "float edgePulse(float value, float center, float width) {\n" +
            "    float halfWidth = max(0.0001, width * 0.5);\n" +
            "    float start = center - halfWidth;\n" +
            "    float end = center + halfWidth;\n" +
            "    if (value <= start || value >= end) return 0.0;\n" +
            "    if (value <= center) {\n" +
            "        return smooth01((value - start) / max(0.0001, center - start));\n" +
            "    }\n" +
            "    return 1.0 - smooth01((value - center) / max(0.0001, end - center));\n" +
            "}\n" +
            "float insetGate(float value, float start, float width) {\n" +
            "    if (value <= start) return 0.0;\n" +
            "    return smooth01((value - start) / max(0.0001, width));\n" +
            "}\n" +
            "float refractionBandInfluence(float distanceInside, float edgeBand) {\n" +
            "    float normalized = clamp(distanceInside / max(edgeBand, 0.0001), 0.0, 1.0);\n" +
            "    float falloff = 1.0 - smooth01(normalized);\n" +
            "    return falloff * falloff;\n" +
            "}\n" +
            "half4 main(float2 coord) {\n" +
            "    float2 center = size * 0.5;\n" +
            "    float2 halfSize = size * 0.5;\n" +
            "    float2 p = coord - center;\n" +
            "    float radius = min(cornerRadius, min(size.x, size.y) * 0.5);\n" +
            "    float sdf = roundedRectSdf(p, halfSize, radius);\n" +
            "    float distInside = max(-sdf, 0.0);\n" +
            "    float baseEdgeBand = max(radius * 0.56, blurRadius * 1.35);\n" +
            "    float2 normal = roundedRectNormal(p, halfSize, radius);\n" +
            "    float2 tangent = float2(normal.y, -normal.x);\n" +
            "    float tangentDenominator = max(1.0, abs(tangent.x) * halfSize.x + abs(tangent.y) * halfSize.y);\n" +
            "    float perimeterSpread = clamp(dot(p, tangent) / tangentDenominator, -1.0, 1.0);\n" +
            "    float strengthFollow = clamp(refractionStrength / " + REFRACTION_STRENGTH_BASELINE + ", 0.0, 3.0);\n" +
            "    float strengthDelta = strengthFollow - 1.0;\n" +
            "    float reflectionBandScale = max(0.72, 1.18 + 0.52 * strengthFollow);\n" +
            "    float reflectionEdgeBand = min(baseEdgeBand * reflectionBandScale, min(halfSize.x, halfSize.y));\n" +
            "    float normalizedInside = clamp(distInside / max(baseEdgeBand, 0.0001), 0.0, 1.0);\n" +
            "    float reflectionNormalizedInside = clamp(distInside / max(reflectionEdgeBand, 0.0001), 0.0, 1.0);\n" +
            "    float bandWeight = refractionBandInfluence(distInside, reflectionEdgeBand);\n" +
            "    float adhesionPeak = edgePulse(reflectionNormalizedInside, 0.118, 0.20 + 0.10 * strengthFollow);\n" +
            "    float spreadPeak = edgePulse(reflectionNormalizedInside, 0.238 + 0.02 * strengthFollow, 0.40 + 0.14 * strengthFollow);\n" +
            "    float signedSpread = sign(perimeterSpread) * (0.16 + 0.84 * sqrt(abs(perimeterSpread)));\n" +
            "    float adhesionInfluence = bandWeight * (0.46 + 0.28 * bandWeight + 0.26 * adhesionPeak);\n" +
            "    float spreadInfluence = bandWeight * spreadPeak * (0.28 + 0.72 * abs(signedSpread)) * (0.58 + 0.42 * adhesionPeak);\n" +
            "    adhesionInfluence *= edgeReflectionStrength;\n" +
            "    spreadInfluence *= edgeReflectionStrength * reflectionSpreadStrength;\n" +
            "    float sideReflectionWeight = smooth01((abs(normal.x) - 0.08) / 0.74);\n" +
            "    sideReflectionWeight = sideReflectionWeight * sideReflectionWeight * (3.0 - 2.0 * sideReflectionWeight);\n" +
            "    float reflectionAxisWeight = mix(1.0, sideReflectionWeight, verticalReflectionSuppression);\n" +
            "    adhesionInfluence *= reflectionAxisWeight;\n" +
            "    spreadInfluence *= reflectionAxisWeight;\n" +
            "    float bridgePulse = edgePulse(normalizedInside, 0.205, 0.11);\n" +
            "    float bridgeInterior = insetGate(normalizedInside, 0.152, 0.07);\n" +
            "    float bridgeProfile = bridgePulse * bridgeInterior * innerReflectionStrength;\n" +
            "    bridgeProfile *= reflectionAxisWeight;\n" +
            "    float bridgeCompression = max(normalizedInside - 0.12, 0.0) * bridgeProfile;\n" +
            "    float bridgeBoost = 8.2 * max(0.18, strengthFollow);\n" +
            "    float interiorReachScale = max(0.55, 1.0 + 0.55 * strengthDelta);\n" +
            "    float interiorStartScale = clamp(1.0 - 0.24 * strengthDelta, 0.56, 1.18);\n" +
            "    float interiorNormalScale = max(0.35, 1.0 + 1.25 * strengthDelta);\n" +
            "    float interiorTangentScale = max(0.32, 1.0 + 1.60 * strengthDelta);\n" +
            "    float edgePositionBias = clamp(1.0 - edgeReflectionStrength, 0.0, 1.0);\n" +
            "    float adhesionReachBase = max(baseEdgeBand * mix(2.2, 1.05, edgePositionBias), radius * mix(0.88, 0.50, edgePositionBias) + blurRadius * mix(0.95, 0.25, edgePositionBias));\n" +
            "    float adhesionReach = min(adhesionReachBase * interiorReachScale, min(halfSize.x, halfSize.y));\n" +
            "    float adhesionStart = baseEdgeBand * mix(0.24 * interiorStartScale, 0.03, edgePositionBias);\n" +
            "    float interiorAdhesion = 1.0 - smooth01(clamp((distInside - adhesionStart) / max(adhesionReach - adhesionStart, 0.0001), 0.0, 1.0));\n" +
            "    float interiorCompression = interiorAdhesion * interiorAdhesion * (0.34 + 0.66 * interiorAdhesion);\n" +
            "    float reflectionInteriorCompression = interiorCompression * reflectionAxisWeight;\n" +
            "    float primaryNormal = 0.66 * adhesionInfluence + bridgeBoost * (0.015 * interiorNormalScale * reflectionInteriorCompression + 0.10 * bridgeProfile + 0.58 * bridgeCompression);\n" +
            "    float primaryTangent = 0.42 * spreadInfluence * signedSpread + bridgeBoost * (0.012 * bridgeProfile + 0.019 * interiorTangentScale * reflectionInteriorCompression) * perimeterSpread * reflectionSpreadStrength;\n" +
            "    float liquidScale = refractionStrength * max(radius, 1.0);\n" +
            "    float2 offset = (normal * primaryNormal + tangent * primaryTangent) * liquidScale;\n" +
            "    float2 sampleCoord = coord - offset;\n" +
            "    float2 sampleInset = float2(0.5, 0.5);\n" +
            "    float2 sampleMax = max(sampleInset, size - sampleInset);\n" +
            "    sampleCoord = clamp(sampleCoord, sampleInset, sampleMax);\n" +
            "    half4 baseColor = backdrop.eval(sampleCoord);\n" +
            "    if (chromaticDispersionStrength <= 0.0001) return baseColor;\n" +
            "    float edgeShape = bandWeight * (0.36 + 0.34 * adhesionPeak + 0.26 * spreadPeak) + 0.16 * bridgeProfile;\n" +
            "    edgeShape *= reflectionAxisWeight;\n" +
            "    edgeShape = clamp(edgeShape, 0.0, 1.0);\n" +
            "    float transmissionReach = min(max(reflectionEdgeBand * (1.10 + 0.18 * strengthFollow), baseEdgeBand * 1.65), min(halfSize.x, halfSize.y));\n" +
            "    float transmissionShape = refractionBandInfluence(distInside, transmissionReach);\n" +
            "    transmissionShape *= smooth01(1.0 - clamp(abs(sdf) / max(transmissionReach, 0.0001), 0.0, 1.0));\n" +
            "    transmissionShape *= reflectionAxisWeight;\n" +
            "    transmissionShape = clamp(transmissionShape * (0.55 + 0.45 * smooth01(strengthFollow * 0.72)), 0.0, 1.0);\n" +
            "    float reflectionShape = clamp(1.35 * adhesionInfluence + 1.55 * spreadInfluence + 0.86 * bridgeProfile, 0.0, 1.0);\n" +
            "    float interiorShape = clamp(reflectionInteriorCompression * (0.22 + 0.42 * innerReflectionStrength) + 1.35 * bridgeCompression, 0.0, 1.0);\n" +
            "    float distortionShape = smooth01(length(offset) / max(1.0, radius * max(refractionStrength, 0.001) * 0.10));\n" +
            "    distortionShape *= smooth01(normalizedInside * 1.7);\n" +
            "    float chromaShape = max(max(edgeShape, transmissionShape), max(reflectionShape, max(interiorShape, distortionShape * 0.55)));\n" +
            "    chromaShape = clamp(chromaShape, 0.0, 1.0);\n" +
            "    float probeDistance = max(1.0, blurRadius + radius * 0.035);\n" +
            "    float2 probeCoord = clamp(sampleCoord - normal * probeDistance, sampleInset, sampleMax);\n" +
            "    float baseLuma = luminance(baseColor);\n" +
            "    float probeLuma = luminance(backdrop.eval(probeCoord));\n" +
            "    float highlightMask = smooth01((max(baseLuma, probeLuma) - 0.18) / 0.72);\n" +
            "    float contrastMask = smooth01(abs(baseLuma - probeLuma) * 2.3);\n" +
            "    float chromaMask = clamp(chromaShape * (0.28 + 0.52 * highlightMask + 0.38 * contrastMask), 0.0, 1.0);\n" +
            "    float directionSign = 1.0;\n" +
            "    if (perimeterSpread < 0.0) directionSign = -1.0;\n" +
            "    float2 rimChromaDir = tangent * directionSign * 0.76 + normal * 0.24;\n" +
            "    float2 transmissionChromaDir = normal * 0.72 + tangent * directionSign * 0.28;\n" +
            "    float2 offsetChromaDir = -offset / max(length(offset), 0.0001);\n" +
            "    float interiorDirectionWeight = clamp(interiorShape * 0.72 + distortionShape * 0.48, 0.0, 0.78);\n" +
            "    float transmissionDirectionWeight = clamp(transmissionShape * (1.0 - interiorDirectionWeight) * 0.58, 0.0, 0.58);\n" +
            "    float2 chromaDir = mix(rimChromaDir, transmissionChromaDir, transmissionDirectionWeight);\n" +
            "    chromaDir = mix(chromaDir, offsetChromaDir, interiorDirectionWeight);\n" +
            "    chromaDir = chromaDir / max(length(chromaDir), 0.0001);\n" +
            "    float shiftPx = min(8.0, chromaticDispersionStrength * chromaMask * (1.20 + 1.35 * strengthFollow) * (1.0 + 0.38 * transmissionShape + 0.48 * reflectionShape + 0.38 * interiorShape) * max(1.0, sqrt(radius) * 0.36));\n" +
            "    if (shiftPx <= 0.001) return baseColor;\n" +
            "    float2 chromaVector = chromaDir * shiftPx;\n" +
            "    float noBlurSoftening = 1.0 - smooth01(blurRadius / 3.0);\n" +
            "    float spectralSoftRadius = noBlurSoftening * (0.42 + min(1.55, shiftPx * 0.20));\n" +
            "    float2 spectralSoftVector = chromaDir * spectralSoftRadius;\n" +
            "    float2 redCoord = sampleCoord - chromaVector * 0.90;\n" +
            "    float2 greenCoord = sampleCoord + chromaVector * 0.10;\n" +
            "    float2 blueCoord = sampleCoord + chromaVector * 1.05;\n" +
            "    half4 redSample = backdrop.eval(clamp(redCoord, sampleInset, sampleMax));\n" +
            "    half4 greenSample = backdrop.eval(clamp(greenCoord, sampleInset, sampleMax));\n" +
            "    half4 blueSample = backdrop.eval(clamp(blueCoord, sampleInset, sampleMax));\n" +
            "    if (spectralSoftRadius > 0.001) {\n" +
            "        half4 redSoftA = backdrop.eval(clamp(redCoord - spectralSoftVector, sampleInset, sampleMax));\n" +
            "        half4 redSoftB = backdrop.eval(clamp(redCoord + spectralSoftVector, sampleInset, sampleMax));\n" +
            "        half4 greenSoftA = backdrop.eval(clamp(greenCoord - spectralSoftVector * 0.72, sampleInset, sampleMax));\n" +
            "        half4 greenSoftB = backdrop.eval(clamp(greenCoord + spectralSoftVector * 0.72, sampleInset, sampleMax));\n" +
            "        half4 blueSoftA = backdrop.eval(clamp(blueCoord - spectralSoftVector, sampleInset, sampleMax));\n" +
            "        half4 blueSoftB = backdrop.eval(clamp(blueCoord + spectralSoftVector, sampleInset, sampleMax));\n" +
            "        redSample = redSample * 0.58 + (redSoftA + redSoftB) * 0.21;\n" +
            "        greenSample = greenSample * 0.60 + (greenSoftA + greenSoftB) * 0.18;\n" +
            "        blueSample = blueSample * 0.58 + (blueSoftA + blueSoftB) * 0.21;\n" +
            "    }\n" +
            "    float3 baseRgb = float3(float(baseColor.r), float(baseColor.g), float(baseColor.b));\n" +
            "    float3 dispersedRgb = float3(float(redSample.r), float(greenSample.g), float(blueSample.b));\n" +
            "    float blend = clamp(chromaticDispersionStrength * chromaMask * 0.82, 0.0, 0.82);\n" +
            "    float3 rgb = mix(baseRgb, dispersedRgb, blend);\n" +
            "    return half4(rgb.r, rgb.g, rgb.b, baseColor.a);\n" +
            "}\n";
```
