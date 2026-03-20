# Figma Style to Tailwind/CSS Mapping Reference

## Typography

| Figma Property | Tailwind Class | CSS |
|---|---|---|
| fontSize: 10 | `text-[10px]` | `font-size: 10px` |
| fontSize: 12 | `text-xs` | `font-size: 12px` |
| fontSize: 14 | `text-sm` | `font-size: 14px` |
| fontSize: 16 | `text-base` | `font-size: 16px` |
| fontSize: 18 | `text-lg` | `font-size: 18px` |
| fontSize: 20 | `text-xl` | `font-size: 20px` |
| fontSize: 24 | `text-2xl` | `font-size: 24px` |
| fontSize: 30 | `text-3xl` | `font-size: 30px` |
| fontSize: 36 | `text-4xl` | `font-size: 36px` |
| fontSize: 48 | `text-5xl` | `font-size: 48px` |
| fontSize: 60 | `text-6xl` | `font-size: 60px` |
| fontWeight: 400 | `font-normal` | `font-weight: 400` |
| fontWeight: 500 | `font-medium` | `font-weight: 500` |
| fontWeight: 600 | `font-semibold` | `font-weight: 600` |
| fontWeight: 700 | `font-bold` | `font-weight: 700` |
| lineHeight: "1.2em" | `leading-[1.2]` | `line-height: 1.2` |
| lineHeight: "1.5em" | `leading-normal` | `line-height: 1.5` |
| textCase: "TITLE" | `capitalize` | `text-transform: capitalize` |
| textCase: "UPPER" | `uppercase` | `text-transform: uppercase` |
| textAlignHorizontal: "CENTER" | `text-center` | `text-align: center` |
| textAlignHorizontal: "LEFT" | `text-left` | `text-align: left` |
| textAlignHorizontal: "RIGHT" | `text-right` | `text-align: right` |

## Layout

| Figma Property | Tailwind Class | CSS |
|---|---|---|
| mode: "row" | `flex flex-row` | `display: flex; flex-direction: row` |
| mode: "column" | `flex flex-col` | `display: flex; flex-direction: column` |
| mode: "none" | (absolute or static) | depends on context |
| justifyContent: "center" | `justify-center` | `justify-content: center` |
| justifyContent: "space-between" | `justify-between` | `justify-content: space-between` |
| alignItems: "center" | `items-center` | `align-items: center` |
| alignItems: "flex-start" | `items-start` | `align-items: flex-start` |
| gap: "8px" | `gap-2` | `gap: 8px` |
| gap: "12px" | `gap-3` | `gap: 12px` |
| gap: "16px" | `gap-4` | `gap: 16px` |
| gap: "20px" | `gap-5` | `gap: 20px` |
| gap: "24px" | `gap-6` | `gap: 24px` |
| padding: "16px" | `p-4` | `padding: 16px` |
| padding: "24px" | `p-6` | `padding: 24px` |
| padding: "0px 24px" | `px-6` | `padding: 0 24px` |

## Sizing

| Figma Property | Tailwind Class | Notes |
|---|---|---|
| horizontal: "hug" | `w-fit` | Shrink to content |
| horizontal: "fill" | `w-full` or `flex-1` | Fill parent |
| horizontal: "fixed", width: 60 | `w-[60px]` | Fixed width |
| vertical: "hug" | `h-fit` | Shrink to content |
| vertical: "fixed", height: 48 | `h-12` or `h-[48px]` | Fixed height |

## Border Radius

| Figma Value | Tailwind Class |
|---|---|
| 0px | `rounded-none` |
| 4px | `rounded` |
| 8px | `rounded-lg` |
| 12px | `rounded-xl` |
| 16px | `rounded-2xl` |
| 100px | `rounded-full` |

## Common Color Patterns

Use exact hex values from Figma. Common patterns:
- Background fills: `bg-[#hexcolor]`
- Text fills: `text-[#hexcolor]`
- Border strokes: `border-[#hexcolor]`
- Semi-transparent: `bg-[rgba(r,g,b,a)]` or `bg-[#hex]/opacity`
  - Example: `rgba(3, 178, 189, 0.1)` → `bg-[#03B2BD]/10`

## SVG Icon Handling

When using SVGs from Figma:
- Figma uses `fill-rule` → React needs `fillRule`
- Figma uses `clip-rule` → React needs `clipRule`
- Figma uses `stroke-width` → React needs `strokeWidth`
- Figma uses `stroke-linecap` → React needs `strokeLinecap`
- Figma uses `stroke-linejoin` → React needs `strokeLinejoin`
- Always check: is the icon drawn with `fill` or `stroke`?
  - fill-based: override color with `fill` prop
  - stroke-based: override color with `stroke` prop

## Image Export Notes

- Figma MCP `download_figma_images` exports PNG at 2x scale by default
- To get actual design size: `pixel size / 2 = design pt size`
- Use `sips -g pixelWidth -g pixelHeight <file>` on macOS to check actual pixel dimensions
