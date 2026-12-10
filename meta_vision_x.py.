# meta_vision_x.py
# META_VISION_X - Cyber Security Tool
# Developer: Parth Sirodariya

import tkinter as tk
from tkinter import filedialog, messagebox, ttk, simpledialog
from PIL import Image, ImageTk
import exifread
import json
import os
from datetime import datetime
from geopy.geocoders import Nominatim # Location mate

class MetaVisionX:
    def __init__(self, root):
        self.root = root
        self.root.title("META_VISION_X - Cyber Security Tool")
        self.root.geometry("1100x750")
        self.root.configure(bg="#1e1e2e")
        self.root.resizable(True, True)

        self.current_image_path = None
        self.image = None
        self.metadata = {}
        self.manual_model_name = None

        self.setup_ui()

    def setup_ui(self):
        # Header
        header_frame = tk.Frame(self.root, bg="#1e1e2e")
        header_frame.pack(fill=tk.X, padx=10, pady=(10, 0))

        title = tk.Label(header_frame, text="META_VISION_X", font=("Arial", 24, "bold"),
                         fg="#89b4fa", bg="#1e1e2e")
        title.pack(side=tk.LEFT)

        dev = tk.Label(header_frame, text="Developer: Parth Sirodariya", font=("Arial", 10),
                       fg="#a6adc8", bg="#1e1e2e")
        dev.pack(side=tk.RIGHT, padx=10)

        # Main container
        main_frame = tk.Frame(self.root, bg="#1e1e2e")
        main_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)

        # Left panel - Image preview and buttons
        left_frame = tk.Frame(main_frame, bg="#313244", width=350)
        left_frame.pack(side=tk.LEFT, fill=tk.Y, padx=(0, 10))
        left_frame.pack_propagate(False)

        preview_label = tk.Label(left_frame, text="Image Preview", font=("Arial", 12, "bold"),
                                 fg="#cdd6f4", bg="#313244")
        preview_label.pack(pady=(10, 5))

        self.image_label = tk.Label(left_frame, bg="#45475a", width=40, height=18,
                                    text="No Image Selected", fg="#6c7086", font=("Arial", 10))
        self.image_label.pack(padx=10, pady=5)

        btn_frame = tk.Frame(left_frame, bg="#313244")
        btn_frame.pack(fill=tk.X, padx=10, pady=10)

        self.upload_btn = tk.Button(btn_frame, text="📂 Upload Image", command=self.upload_image,
                                    bg="#89b4fa", fg="#1e1e2e", font=("Arial", 11, "bold"),
                                    relief=tk.FLAT, cursor="hand2", pady=8)
        self.upload_btn.pack(fill=tk.X, pady=4)
        
        self.model_btn = tk.Button(btn_frame, text="📱 Add Model Manually", command=self.add_manual_model,
                                   bg="#cba6f7", fg="#1e1e2e", font=("Arial", 11, "bold"),
                                   relief=tk.FLAT, cursor="hand2", pady=8)
        self.model_btn.pack(fill=tk.X, pady=4)

        self.clear_btn = tk.Button(btn_frame, text="🗑️ Clear Image", command=self.clear_image,
                                   bg="#f38ba8", fg="#1e1e2e", font=("Arial", 11, "bold"),
                                   relief=tk.FLAT, cursor="hand2", pady=8)
        self.clear_btn.pack(fill=tk.X, pady=4)

        self.export_txt_btn = tk.Button(btn_frame, text="📄 Export as TXT", command=self.export_txt,
                                        bg="#a6e3a1", fg="#1e1e2e", font=("Arial", 11, "bold"),
                                        relief=tk.FLAT, cursor="hand2", pady=8)
        self.export_txt_btn.pack(fill=tk.X, pady=4)

        self.export_json_btn = tk.Button(btn_frame, text="📋 Export as JSON", command=self.export_json,
                                         bg="#fab387", fg="#1e1e2e", font=("Arial", 11, "bold"),
                                         relief=tk.FLAT, cursor="hand2", pady=8)
        self.export_json_btn.pack(fill=tk.X, pady=4)

        # Right panel
        right_frame = tk.Frame(main_frame, bg="#313244")
        right_frame.pack(side=tk.RIGHT, fill=tk.BOTH, expand=True)

        meta_label = tk.Label(right_frame, text="Metadata Information", font=("Arial", 12, "bold"),
                              fg="#cdd6f4", bg="#313244")
        meta_label.pack(pady=(10, 5))

        tree_frame = tk.Frame(right_frame, bg="#313244")
        tree_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=(0, 10))

        scrollbar = ttk.Scrollbar(tree_frame)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)

        style = ttk.Style()
        style.theme_use("clam")
        style.configure("Treeview", background="#45475a", foreground="#cdd6f4",
                        fieldbackground="#45475a", rowheight=28, font=("Arial", 10))
        style.configure("Treeview.Heading", background="#585b70", foreground="#cdd6f4",
                        font=("Arial", 11, "bold"))
        style.map("Treeview", background=[("selected", "#89b4fa")],
                  foreground=[("selected", "#1e1e2e")])

        self.tree = ttk.Treeview(tree_frame, columns=("Property", "Value"), show="headings",
                                 yscrollcommand=scrollbar.set)
        self.tree.heading("Property", text="Property")
        self.tree.heading("Value", text="Value")
        self.tree.column("Property", width=220, anchor=tk.W)
        self.tree.column("Value", width=450, anchor=tk.W)
        self.tree.pack(fill=tk.BOTH, expand=True)
        scrollbar.config(command=self.tree.yview)

        self.status_var = tk.StringVar()
        self.status_var.set("Ready - Please upload an image")
        status_bar = tk.Label(self.root, textvariable=self.status_var, bd=1, relief=tk.SUNKEN,
                              anchor=tk.W, bg="#181825", fg="#a6adc8", font=("Arial", 9), padx=10)
        status_bar.pack(side=tk.BOTTOM, fill=tk.X)

    def add_manual_model(self):
        if not self.current_image_path:
            messagebox.showwarning("No Image", "Pehla koi image upload karo.")
            return
        model_name = simpledialog.askstring("Add Model Name", "Enter Device/Camera Model (e.g., iPhone 14 Pro):")
        if model_name:
            self.manual_model_name = model_name
            self.extract_metadata()
            self.status_var.set(f"Manually added model: {model_name}")

    def upload_image(self):
        file_path = filedialog.askopenfilename(
            title="Select an Image",
            filetypes=[("Image Files", "*.jpg *.jpeg *.png *.webp *.tiff *.tif *.bmp"),
                       ("All Files", "*.*")]
        )
        if not file_path:
            return

        try:
            self.current_image_path = file_path
            self.image = Image.open(file_path)
            self.manual_model_name = None
            self.update_preview()
            self.extract_metadata()
            self.status_var.set(f"Loaded: {os.path.basename(file_path)}")
        except Exception as e:
            messagebox.showerror("Error", f"Failed to load image:\n{str(e)}")

    def update_preview(self):
        if self.image is None:
            return
        preview = self.image.copy()
        preview.thumbnail((350, 350), Image.LANCZOS)
        if preview.mode in ("RGBA", "P", "LA"):
            background = Image.new("RGB", preview.size, (69, 71, 90))
            if preview.mode == "RGBA":
                background.paste(preview, mask=preview.split()[-1])
            elif preview.mode == "P":
                preview = preview.convert("RGB")
                background.paste(preview, (0, 0))
            elif preview.mode == "LA":
                background.paste(preview, mask=preview.split()[-1])
            preview = background
        elif preview.mode != "RGB":
            preview = preview.convert("RGB")
        self.photo = ImageTk.PhotoImage(preview)
        self.image_label.config(image=self.photo, text="", width=350, height=350)

    def get_exif_data(self):
        exif_data = {}
        try:
            with open(self.current_image_path, "rb") as f:
                tags = exifread.process_file(f, details=True)
                for tag, value in tags.items():
                    if tag not in ("JPEGThumbnail", "TIFFThumbnail", "Filename", "EXIF MakerNote"):
                        exif_data[tag] = str(value)
        except Exception:
            pass
        return exif_data

    def get_gps_location(self, exif):
        """EXIF ma thi GPS kadhine City ma convert kare"""
        def to_decimal(values):
            d, m, s = [float(x.num) / float(x.den) for x in values.values]
            return d + (m / 60.0) + (s / 3600.0)

        try:
            if "GPS GPSLatitude" in exif and "GPS GPSLongitude" in exif:
                lat = to_decimal(exif["GPS GPSLatitude"])
                lon = to_decimal(exif["GPS GPSLongitude"])

                # South ane West mate minus sign
                if str(exif.get("GPS GPSLatitudeRef", "")) == "S":
                    lat = -lat
                if str(exif.get("GPS GPSLongitudeRef", "")) == "W":
                    lon = -lon

                # City Name mate geopy use karvu
                geolocator = Nominatim(user_agent="meta_vision_x")
                location = geolocator.reverse(f"{lat}, {lon}", exactly_one=True)
                
                if location:
                    address = location.raw.get('address', {})
                    city = address.get('city', address.get('town', address.get('village', 'Unknown')))
                    state = address.get('state', 'Unknown')
                    country = address.get('country', 'Unknown')
                    return f"{city}, {state}, {country} (Lat: {lat:.4f}, Lon: {lon:.4f})"
            return "No GPS Data (Location Off / Stripped)"
        except Exception:
            return "GPS Data Exists (Internet Required for City Name)"

    def format_value(self, value):
        if value is None or str(value).strip() == "":
            return "Not Found (EXIF stripped)"
        return str(value)

    def extract_metadata(self):
        for item in self.tree.get_children():
            self.tree.delete(item)
        self.metadata = {}
        if not self.current_image_path or not self.image:
            return

        img = self.image
        width, height = img.size
        file_size = os.path.getsize(self.current_image_path)
        file_size_str = self.format_file_size(file_size)
        img_format = img.format if img.format else "Not Found"
        img_mode = img.mode if img.mode else "Not Found"

        file_stat = os.stat(self.current_image_path)
        file_creation_time = datetime.fromtimestamp(file_stat.st_ctime).strftime('%Y-%m-%d %H:%M:%S')
        file_modified_time = datetime.fromtimestamp(file_stat.st_mtime).strftime('%Y-%m-%d %H:%M:%S')

        mode_map = {
            "RGB": "RGB (True Color)", "RGBA": "RGBA (True Color + Alpha)",
            "L": "Grayscale (8-bit)", "LA": "Grayscale + Alpha",
            "P": "Palette", "CMYK": "CMYK", "1": "1-bit B&W",
            "I": "32-bit Integer", "F": "32-bit Float"
        }
        color_mode = mode_map.get(img_mode, img_mode)

        dpi = img.info.get("dpi", (0, 0))
        if dpi and dpi != (0, 0) and dpi[0] > 0:
            resolution = f"{dpi[0]} x {dpi[1]} DPI"
        else:
            resolution = "Standard Web Resolution (No DPI Tag)"

        exif = self.get_exif_data()

        # GPS Location kadho
        gps_location = self.get_gps_location(exif)

        make = exif.get("Image Make", None)
        model = exif.get("Image Model", None)

        if self.manual_model_name:
            model = f"{self.manual_model_name} (Manual Entry)"
            make = "Manual Entry"
        elif not model:
            file_name_lower = os.path.basename(self.current_image_path).lower()
            if "screenshot" in file_name_lower or "screen" in file_name_lower:
                model = "Screenshot (Mobile/PC)"
                make = "System Screen Capture"
            elif "whatsapp" in file_name_lower:
                model = "WhatsApp Image"
                make = "Meta (WhatsApp)"
            else:
                model = "Unknown Device"
                make = "Unknown"

        datetime_orig = exif.get("EXIF DateTimeOriginal", None)
        datetime_digit = exif.get("EXIF DateTimeDigitized", None)
        iso = exif.get("EXIF ISOSpeedRatings", None)
        exposure = exif.get("EXIF ExposureTime", None)
        aperture = exif.get("EXIF FNumber", None)
        focal_length = exif.get("EXIF FocalLength", None)
        software = exif.get("Image Software", None)

        if datetime_orig:
            date_time = datetime_orig
            date_source = "Camera EXIF"
        elif datetime_digit:
            date_time = datetime_digit
            date_source = "Camera EXIF"
        else:
            date_time = f"{file_creation_time} (File System)"
            date_source = "Windows File System"

        if aperture:
            try:
                fnum = float(eval(str(aperture)))
                aperture = f"f/{fnum:.1f}"
            except Exception:
                aperture = str(aperture)

        if exposure:
            try:
                if "/" in str(exposure):
                    num, den = str(exposure).split("/")
                    exposure = f"{num}/{den} sec"
                else:
                    exposure = f"{exposure} sec"
            except Exception:
                exposure = str(exposure)

        if focal_length:
            focal_length = f"{focal_length} mm"

        if not exif:
            note = "⚠️ No Camera EXIF data found. Image likely from Screenshot or Social Media."
        else:
            note = "✅ EXIF Data Successfully Extracted."

        self.metadata = {
            "Status": {
                "EXIF Detection": note
            },
            "File Information": {
                "File Name": os.path.basename(self.current_image_path),
                "File Path": self.current_image_path,
                "File Size": file_size_str,
                "Image Format": img_format,
                "File Created On": file_creation_time,
                "File Modified On": file_modified_time,
            },
            "Image Properties": {
                "Width": f"{width} px",
                "Height": f"{height} px",
                "Resolution": resolution,
                "Color Mode": color_mode,
                "Photo Source / Device": model,
            },
            # **AAHIYA GPS LOCATION ADD KARYU CHE**
            "Location Information": {
                "GPS City / Area": gps_location,
            },
            "Camera Information": {
                "Camera Manufacturer": make,
                "Camera Model": model,
            },
            "Date & Time": {
                "Date/Time (Real)": date_time,
                "Source of Date": date_source,
                "Date Time Original (EXIF)": datetime_orig,
                "Date Time Digitized (EXIF)": datetime_digit,
            },
            "Camera Settings": {
                "ISO": iso,
                "Exposure Time": exposure,
                "Aperture": aperture,
                "Focal Length": focal_length,
            },
            "Software": {
                "Editing Software": software,
            },
        }

        if exif:
            other_exif = {}
            for key, value in exif.items():
                other_exif[key] = str(value)
            self.metadata["All EXIF Metadata"] = other_exif

        for category, items in self.metadata.items():
            cat_id = self.tree.insert("", tk.END, values=(f"▶ {category}", ""),
                                      tags=("category",))
            for prop, val in items.items():
                display_val = self.format_value(val)
                self.tree.insert(cat_id, tk.END, values=(f"   {prop}", display_val))

        self.tree.tag_configure("category", background="#585b70", foreground="#89b4fa",
                                font=("Arial", 10, "bold"))

    def format_file_size(self, size):
        for unit in ["B", "KB", "MB", "GB"]:
            if size < 1024:
                return f"{size:.2f} {unit}"
            size /= 1024
        return f"{size:.2f} TB"

    def clear_image(self):
        self.current_image_path = None
        self.image = None
        self.metadata = {}
        self.manual_model_name = None
        self.image_label.config(image="", text="No Image Selected", width=40, height=18)
        for item in self.tree.get_children():
            self.tree.delete(item)
        self.status_var.set("Cleared - Please upload an image")

    def export_txt(self):
        if not self.metadata:
            messagebox.showwarning("No Data", "No metadata to export. Please upload an image first.")
            return
        file_path = filedialog.asksaveasfilename(
            title="Save TXT Report", defaultextension=".txt",
            filetypes=[("Text Files", "*.txt"), ("All Files", "*.*")], initialfile="metadata_report.txt"
        )
        if not file_path:
            return
        try:
            with open(file_path, "w", encoding="utf-8") as f:
                f.write("=" * 60 + "\n")
                f.write("META_VISION_X - Metadata Report\n")
                f.write("Developer: Parth Sirodariya\n")
                f.write(f"Generated: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
                f.write("=" * 60 + "\n\n")
                for category, items in self.metadata.items():
                    f.write(f"[{category}]\n")
                    f.write("-" * 50 + "\n")
                    for prop, val in items.items():
                        f.write(f"  {prop}: {self.format_value(val)}\n")
                    f.write("\n")
            messagebox.showinfo("Success", f"TXT report saved to:\n{file_path}")
            self.status_var.set(f"Exported TXT: {os.path.basename(file_path)}")
        except Exception as e:
            messagebox.showerror("Error", f"Failed to export TXT:\n{str(e)}")

    def export_json(self):
        if not self.metadata:
            messagebox.showwarning("No Data", "No metadata to export. Please upload an image first.")
            return
        file_path = filedialog.asksaveasfilename(
            title="Save JSON Report", defaultextension=".json",
            filetypes=[("JSON Files", "*.json"), ("All Files", "*.*")], initialfile="metadata_report.json"
        )
        if not file_path:
            return
        try:
            export_data = {
                "tool": "META_VISION_X",
                "developer": "Parth Sirodariya",
                "generated": datetime.now().isoformat(),
                "metadata": self.metadata
            }
            with open(file_path, "w", encoding="utf-8") as f:
                json.dump(export_data, f, indent=4, ensure_ascii=False)
            messagebox.showinfo("Success", f"JSON report saved to:\n{file_path}")
            self.status_var.set(f"Exported JSON: {os.path.basename(file_path)}")
        except Exception as e:
            messagebox.showerror("Error", f"Failed to export JSON:\n{str(e)}")


if __name__ == "__main__":
    root = tk.Tk()
    app = MetaVisionX(root)
    root.mainloop()
